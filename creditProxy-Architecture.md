# 6. creditProxy Architecture

creditProxy is the only part of TheTaleTribe that's allowed to talk to an actual LLM provider. It exists so that "call the AI" and "meter what that call costs" are handled in exactly one place, instead of being scattered across every feature that happens to need AI.

## The four services

| Service | Port | Job | Backing store |
|---|---|---|---|
| **gateway** | `:8080` | The front door — orchestrates the whole flow | — (stateless) |
| **usage** | `:8081` | Credit accounting: reserve, commit, release | Redis |
| **llmproxy** | `:8082` | Actually calls Gemini / Claude / OpenAI / Ollama (or a per-request BYOK key) | External LLM APIs |
| **ledger** | `:8083` | Append-only audit log of every credit event | Postgres |

Each is a single small Go binary, and all inter-service calls are plain HTTP JSON — no gRPC, no message queue. Simplicity here is deliberate: this is a billing-adjacent system, and the fewer moving parts, the easier it is to reason about "could money ever leak."

## Local development

```mermaid
flowchart LR
    Client -->|":8080"| Gateway
    Gateway --> Usage[Usage :8081]
    Gateway --> LLMProxy[LLM Proxy :8082]
    Gateway --> Ledger[Ledger :8083]
    Usage --> Redis[(Redis 7)]
    Ledger --> Postgres[(Postgres 16)]
    LLMProxy --> Providers["Gemini / OpenAI /<br/>Anthropic / Ollama / mock"]
```

`docker compose up --build` starts all four services plus Redis and Postgres with sane defaults — no extra configuration needed to get a fully working stack. Only the gateway is published to the host; the other three are reachable only inside the Docker network.

## Production (Google Cloud Run)

```mermaid
flowchart LR
    Agent["taleTribe-agents<br/>(Cloud Run)"] -->|"HTTPS + OIDC token"| Gateway
    Gateway -->|OIDC| Usage
    Gateway -->|OIDC| LLMProxy
    Gateway -->|OIDC| Ledger
    Usage --> UpstashRedis[("Upstash Redis")]
    Ledger --> Neon[("Neon Postgres")]
    LLMProxy --> Providers2["LLM APIs"]
```

All four services run with `min_instance_count = 0` **except the gateway**, which keeps one warm instance. That's not a performance nicety — Cloud Run v2 can lose its frontend routing when a service scales all the way to zero and back, which shows up as a stray Google 404 page instead of your service responding. Keeping one gateway instance warm avoids that at a cost of roughly $2–4/month.

Redis and Postgres are **not** GCP's own managed offerings — they're Upstash and Neon respectively. Cloud Run is serverless and doesn't live in a VPC by default; connecting to Cloud Memorystore (GCP's managed Redis) would require a VPC connector running two always-on VMs, adding roughly $45/month in fixed cost regardless of traffic. Upstash and Neon both speak plain HTTPS/TCP with TLS, so Cloud Run can reach them with no VPC at all — and both have free tiers generous enough to cover early production traffic.

## BYOK skips the accounting almost entirely

When a request carries a user's own API key (`byok_provider` + `byok_api_key`), the gateway skips the `usage` service completely — no reservation, no commit, no platform daily counter touched. It still writes one audit row to the `ledger` (`byok_generate`) so there's a record the call happened, but nothing about the user's platform credit balance changes. Full detail in [doc 8](BYOK-Architecture).

## What "atomic" actually buys you here

Every credit mutation (reserve, commit, release) runs as a **Lua script inside Redis**, which means the read-check-write sequence ("does this user have enough credits? if so, deduct them") happens as one indivisible operation. Without that, two concurrent requests from the same user could both read "100 credits available," both decide they can proceed, and both deduct — leaving the balance wrong. The Lua script makes that race impossible by construction, not by careful ordering of application code.

## Storage shapes, briefly

```
Redis:
  user:credits:<userId>        →  integer balance
  reservation:<reservationId>  →  hash { user_id, amount, status }
  platform:daily:<YYYY-MM-DD>  →  integer, all non-BYOK requests today

Postgres — ledger_events:
  id, idempotency_key (unique), user_id, reservation_id,
  event_type, credits, payload (jsonb), created_at
```

The Postgres schema is applied automatically by the ledger service at startup — there's no separate migration step to remember.

## Why four services and not one

- **Independent scaling.** `llmproxy` handles slow, memory-heavier outbound LLM calls (5–30 seconds each); `usage` and `ledger` handle fast, tiny operations (milliseconds). Splitting them means a burst of LLM traffic scales only the piece that needs it.
- **Independent failure.** If the ledger's Postgres connection has a bad day, the gateway still reserves, calls the LLM, and commits credits correctly — the ledger write is fire-and-forget, so an audit-log hiccup never blocks a real user's request.
- **One clear place for the money logic.** `usage` is the only service that touches credit balances. Anyone auditing "can this system ever overspend" has exactly one small Go service to read, not a billing check smeared across every feature.

See [doc 7](Credit-Reservation-Flow) for the exact request-by-request sequence, and [doc 10](Deployment-and-Infrastructure) for how this actually gets deployed and what it costs to run.
