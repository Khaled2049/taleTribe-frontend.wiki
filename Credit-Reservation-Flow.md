# 7. Credit Reservation & Commit Flow

This is the exact sequence creditProxy runs for every single non-BYOK AI call: reserve an estimate up front, make the call, then true up to the actual cost. Reserve-then-reconcile exists so a user is never charged before the system knows the call actually happened — and never left uncharged if it did.

## The core idea in one sentence

You don't know exactly how many tokens an LLM response will use until it's done generating — so creditProxy **reserves an estimate first** (holding that many credits aside), makes the call, and **reconciles the reservation to the real number** once the response comes back.

## The full happy path

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Usage
    participant LLMProxy as LLM Proxy
    participant Ledger
    participant Redis

    Client->>Gateway: POST /v1/generate {prompt, user_id}
    Gateway->>Usage: POST /v1/reservations {estimated_credits}
    Usage->>Redis: platform daily cap check (see below)
    Usage->>Redis: Lua: DECRBY balance, HSET reservation, EXPIRE
    Usage-->>Gateway: 200 {reservation_id}
    Gateway->>Ledger: (fire-and-forget) credits_reserved

    Gateway->>LLMProxy: POST /v1/generate {prompt, ...}
    LLMProxy->>LLMProxy: call Gemini / Claude / OpenAI
    LLMProxy-->>Gateway: {output, usage: {total_tokens}}  // provider's real counts

    Gateway->>Usage: POST /v1/reservations/{id}/commit {actual_credits}
    Usage->>Redis: Lua: reconcile reserved vs actual
    Usage-->>Gateway: 200 committed
    Gateway->>Ledger: (fire-and-forget) credits_committed

    Gateway-->>Client: 200 {reservation_id, estimated_credits, actual_credits, response}
```

**Credits are derived from tokens.** The gateway divides real token usage by `TOKENS_PER_CREDIT` (default 100) at both reserve and commit, so `1 credit = 100 tokens`. The reserve amount is the *true ceiling* (`promptTokens + max_output_tokens`) and `actual_credits` comes from the provider's real reported usage. See [Token Economics & the Reservation Overhaul](Token-Economics-and-Reservations) for the full model — this doc's older "one credit is one token" framing is superseded there.

## The platform daily cap fires before any per-user check

Before a single credit is reserved for *any* user, the usage service checks one global counter: how many non-BYOK requests has the whole platform served today?

```mermaid
flowchart TD
    Req["Reservation request arrives"] --> Check{"platform:daily:today\n>= PLATFORM_DAILY_REQUEST_LIMIT?"}
    Check -- "yes" --> Reject["Reject — 402\n'platform daily request limit reached'\n(user's own balance untouched)"]
    Check -- "no" --> Incr["Atomically increment the counter"]
    Incr --> UserCheck["Proceed to per-user\ncredit reservation"]
```

This runs as one atomic Redis script, keyed on the UTC date, and auto-expires after 25 hours so nothing needs manual cleanup at midnight. The limit is configured as a deliberate buffer under the LLM provider's free-tier daily request cap, so the whole platform can never accidentally exceed what the provider allows for free, no matter how many users sign up. BYOK requests never touch this counter at all, since they never reach this code path.

## Reconciling the estimate against reality

Once the real token count comes back, the commit step handles three possible outcomes, all inside one atomic script:

| Case | What happens |
|---|---|
| **actual == reserved** | Nothing to adjust — just mark the reservation `committed` |
| **actual < reserved** (the model used fewer tokens than estimated) | Refund the difference back to the user's balance |
| **actual > reserved** (the model used more) | Deduct the extra from the user's balance — or reject with 402 if their balance can't cover it |

```json
// example: estimated 500, actual came back as 340
// → refund of 160 credits, reservation now shows amount: 340, status: committed
```

## When the LLM call itself fails

Reservations don't get to sit around forever if something goes wrong downstream:

```mermaid
sequenceDiagram
    participant Gateway
    participant Usage
    participant LLMProxy as LLM Proxy

    Gateway->>Usage: reserve
    Usage-->>Gateway: reserved
    Gateway->>LLMProxy: generate
    LLMProxy-->>Gateway: 5xx error
    Gateway->>Usage: release {reason: "llm_failure"}
    Usage->>Usage: refund the full reserved amount
    Gateway-->>Gateway: 502 to the original client
```

A reservation also has a **180-second TTL**. If the whole gateway process crashed between reserve and commit/release, Redis auto-expires the reservation and the credits go back automatically — no manual cleanup, no stuck balances.

## Idempotency: making retries safe

Every ledger write carries a composed key so retried requests don't create duplicate audit entries:

```
Client sends header:  Idempotency-Key: order-abc-123

Gateway derives:
  order-abc-123:reserve   → credits_reserved event
  order-abc-123:commit    → credits_committed event
  order-abc-123:release   → credits_released event (only on failure)
```

Postgres enforces uniqueness on that key, so replaying the same event is a safe no-op rather than a duplicate row. If a client doesn't supply a header, the gateway generates one — idempotency is opt-in for the caller but never skipped internally.

## Why estimate-then-reconcile, instead of just charging after the fact

Charging only after the LLM responds sounds simpler, but it means there's a window — however small — where a user could fire off many concurrent requests before any of them are billed, since none of them would show up as "in flight" yet. Reserving first makes every in-flight request visible and accounted for immediately, closing that window, at the small cost of an extra reconcile step once the real number is known.
