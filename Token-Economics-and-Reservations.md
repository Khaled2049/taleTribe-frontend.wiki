# 12. Token Economics & the Reservation Overhaul

This documents a four-part change to how TheTaleTribe meters AI usage. It supersedes the "**one credit is one token**" model described in [Credit Reservation & Commit Flow](Credit-Reservation-Flow): a credit is now a coarser, meaningful unit, output limits are per-feature, generation prompts are bounded, and reservations hold the true ceiling and reconcile against the provider's *real* token counts.

If you only read one section, read [The tokenomics](#the-tokenomics).

---

## The problem

Four issues compounded into "credits vanish almost instantly."

**1. A credit was literally one token.** The gateway committed `actual_credits = response.usage.total_tokens` with no conversion. The free grant was `INITIAL_CREDITS = 10,000` — i.e. **10,000 tokens of total traffic**. On `gemini-2.5-flash-lite` (~$0.10 / 1M input, ~$0.40 / 1M output) that entire free tier is worth about **$0.0025** of real spend. The number *looked* generous and evaporated in one or two actions.

**2. Every call requested `max_output_tokens = 8192`.** The value was hardcoded in the agents' `_build_payload`, so a one-sentence chat reply and a full chapter draft reserved the same ceiling.

**3. Generation sent every entity.** `format_context_for_prompt` rendered *all* characters, places, and plots (up to `COLLECTION_FETCH_LIMIT = 200` each) on every generation call. A fleshed-out story pushed thousands of prompt tokens into every request — most of them irrelevant to the scene being written.

**4. The reservation was a guess, not a ceiling — and billed a re-estimate.** The reserve amount was `promptTokens + min(maxCompletion, max(256, promptTokens))`, and the committed cost was a word-count *estimate* of the output text — the provider's real `usageMetadata` was parsed away and discarded.

### The consequences

- **The free tier lasted ~1 chapter generation or ~2 chat messages.** (See the numbers in [The tokenomics](#the-tokenomics).)
- **Users hit "insufficient credits" before actually running out.** Because issue #2 reserved ~2× the prompt and issue #4 held it for the whole call, a second request's reservation could fail while the balance was still positive — blocked by a *hold*, not by real spend.
- **Prompts were needlessly large** (issue #3), raising real Gemini spend and latency and diluting output quality with irrelevant context.
- **A small solvency gap.** Reserving less than `prompt + maxCompletion` meant the model could legally emit more than was held; the commit's extra-charge path could then fail *after* the (already-paid) provider call.

---

## The fixes

### Fix 1 — A credit is worth `TOKENS_PER_CREDIT` tokens

The gateway now divides real token usage by a configurable ratio (`TOKENS_PER_CREDIT`, default **100**) when it reserves and commits:

```go
// pkg/tokens/tokens.go — ceil division, floor of 1 credit for any usage
func ToCredits(tokenCount, tokensPerCredit int64) int64 { ... }
```

`INITIAL_CREDITS` stays `10,000`, but a credit now buys 100 tokens, so the free grant is worth **1,000,000 tokens** — about **100×** more usable AI. Ceiling division keeps the invariant that reserved-credits ≥ actual-credits whenever reserved-tokens ≥ actual-tokens, so the [commit refund path](Credit-Reservation-Flow#reconciling-the-estimate-against-reality) stays correct.

Because the *displayed* numbers don't change (a 10,000-credit balance still reads "10,000"), **no frontend change was required** — the low-balance threshold and top-up tiers stay valid as-is.

### Fix 2 — Per-tool `max_output_tokens`

`generate_content_async` and `generate_structured_content` now take a `max_output_tokens` argument (default `DEFAULT_MAX_OUTPUT_TOKENS = 2048`), and each tool passes a realistic cap:

| Tool | Cap | Why |
|---|---|---|
| Chapter generation | 8192 | Full chapter draft |
| Story choices (opening / ending) | 6144 | Opening scene + 3 prose branches, or a multi-paragraph ending |
| Story choices (continuation) | 4096 | 3 short branches |
| Brainstorm ideas | 2048 | A handful of idea blocks |
| Character brainstorm | 1536 | One profile + backstory |
| Plot brainstorm | 1024 | One plot element |
| Chat with context | 1024 | 1–3 sentence replies |
| Enhance text | 1024 | Rework of a selection |
| Enhance wizard input | 512 | 2–4 sentences |
| Next-line suggestions | 512 | Exactly 3 short lines |
| Chapter summary | 256 | 2–3 sentences |

A tight per-tool ceiling is what makes Fix 4 (reserving the true ceiling) comfortable instead of enormous.

### Fix 3 — Bounded generation context

`format_context_for_prompt` now renders at most `ENTITY_CONTEXT_LIMIT = 12` entities of each kind, chosen by most-recent `updatedAt` (a cheap proxy for "what the author is actively working on"), and appends a `"… and N more not shown"` line. Small stories are untouched; large ones stop shipping their entire cast into every prompt.

> This only affects the **generation** tools (chapter, story-choices, next-line, the three brainstormers). Chat already uses the bounded [slim context + RAG path](RAG-and-Vector-Memory).

### Fix 4 — Authorization-hold reservations + real usage

Two changes turn the reservation into a correct pre-authorization:

- **Reserve the true ceiling.** `EstimatePromptAndMaxCompletion` now returns `promptTokens + maxCompletion` — the maximum the call can physically cost — so a call is never made unless the user can pay its worst case. The solvency gap is gone.
- **Commit the provider's real usage.** `llmproxy` now parses `usageMetadata` from Gemini (and `usage` from Claude/OpenAI, `*_eval_count` from Ollama) and bills those exact counts, falling back to the word-count estimate only for providers/responses that don't report usage (e.g. mock).

The commit still reconciles as before — with true-ceiling holds, actual ≤ reserved almost always, so the **refund** path dominates.

---

## The tokenomics

**What a credit is worth.** `1 credit = 100 tokens`. On `gemini-2.5-flash-lite`, 1,000,000 tokens (the free grant) costs roughly **$0.10–$0.40** of real provider spend depending on the input/output mix — so the grant is genuinely generous now, not a rounding error.

**Cost of a typical action** (≈1.3 tokens/word; illustrative):

| Action | Tokens (prompt + output) | Credits (÷100) | Before (1 credit = 1 token) |
|---|---|---|---|
| Chat message | ~4,000 + ~500 | **~45** | ~4,500 |
| Chapter generation | ~4,000 + ~4,000 | **~80** | ~8,000 |
| Next-line suggestion | ~1,600 + ~150 | **~18** | ~1,750 |

**Free-grant longevity:**

| | Before | After |
|---|---|---|
| Free grant | 10,000 credits = 10,000 tokens | 10,000 credits = 1,000,000 tokens |
| ≈ chapter generations | ~1 | **~100+** |
| ≈ chat messages | ~2 | **~200+** |
| Real $ value of grant | ~$0.0025 | ~$0.10–$0.40 |

**Where the money is actually saved vs. re-priced.** Fix 1 (the ratio) is a *denomination* change — it makes the free tier usable and stops premature blocking, but it doesn't by itself lower provider spend. The real per-call spend reduction comes from **Fix 3** (smaller prompts — a large story can shed several thousand prompt tokens per generation) and **Fix 2** (bounded, right-sized outputs). Fix 4 makes billing *accurate* (real tokens, not a heuristic that could be 20–40% off), so what users are charged finally matches what the provider actually bills. `flash-lite` is cheap in absolute terms, so the headline win is **user experience and free-tier headroom**; the spend reduction is real but modest per call and compounds with scale and story size.

---

## How the APIs interact

The per-tool cap is set in the agents, threaded to the gateway, and the gateway owns the token↔credit conversion. The provider's real usage flows back through `llmproxy` for the commit.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Browser
    participant Fn as Firebase Function
    participant Agent as Agents (tool)
    participant GW as Gateway
    participant Usage
    participant LLM as LLM Proxy
    participant Prov as Gemini

    UI->>Fn: generate request (+ Firebase token)
    Fn->>Fn: checkAiAccess (BYOK bypasses quota)
    Fn->>Agent: POST /agent/execute {action, params}
    Agent->>Agent: tool sets max_output_tokens (e.g. chapter=8192, chat=1024)
    Agent->>Agent: build prompt (context bounded to top-12 entities/kind)
    Agent->>GW: POST /v1/generate {prompt, max_output_tokens}

    Note over GW: reserve = ceil((promptTokens + maxOutputTokens) / TOKENS_PER_CREDIT)
    GW->>Usage: POST /v1/reservations {estimated_credits}
    Usage-->>GW: reserved

    GW->>LLM: POST /v1/generate {prompt, max_output_tokens}
    LLM->>Prov: generateContent
    Prov-->>LLM: {text, usageMetadata: {promptTokenCount, candidatesTokenCount}}
    LLM-->>GW: {output, usage: {total_tokens}}  // real counts

    Note over GW: actual = ceil(real total_tokens / TOKENS_PER_CREDIT)
    GW->>Usage: POST /reservations/{id}/commit {actual_credits}
    Usage-->>GW: committed (refunds ceiling − actual)
    GW-->>Agent: {estimated_credits, actual_credits, response}
    Agent-->>Fn: {output}
    Fn-->>UI: result
```

**Responsibility split:**

```mermaid
flowchart LR
    subgraph Agents
      A1["per-tool max_output_tokens"]
      A2["bounded entity context (top-N)"]
    end
    subgraph Gateway
      G1["reserve TRUE ceiling"]
      G2["tokens -> credits (ratio)"]
    end
    subgraph LLMProxy
      L1["parse provider usageMetadata"]
      L2["estimate fallback (mock)"]
    end
    subgraph Usage
      U1["hold / reconcile in credits"]
    end
    A1 --> G1 --> U1
    A2 --> G1
    L1 --> G2 --> U1
    L2 --> G2
```

Token→credit conversion, at both the reserve and commit boundary:

```mermaid
flowchart TD
    T["token count"] --> C{"tokenCount <= 0?"}
    C -- yes --> Z["0 credits"]
    C -- no --> D["ceil(tokenCount / TOKENS_PER_CREDIT)"]
    D --> F["max(1, ...)  // any real usage costs >= 1 credit"]
```

---

## What changed where

| Concern | Repo / file |
|---|---|
| `ToCredits`, true-ceiling estimate | `creditProxy/pkg/tokens/tokens.go` |
| Ratio applied at reserve + commit | `creditProxy/cmd/gateway/main.go` (`TOKENS_PER_CREDIT`) |
| Real provider usage parsing | `creditProxy/cmd/llmproxy/{gemini,anthropic,openai,ollama}.go`, `provider.go`, `main.go` |
| Per-tool output caps | `taleTribe-agents/agents/storyAgent/llm_provider.py` + each `tools/*.py` |
| Bounded context | `taleTribe-agents/agents/storyAgent/context_builder.py` (`ENTITY_CONTEXT_LIMIT`) |
| Config | `.env.example`, `docker-compose.yml`, `terraform/{main,variables}.tf` |

## Configuration reference

| Env var | Service | Default | Meaning |
|---|---|---|---|
| `TOKENS_PER_CREDIT` | gateway | `100` | Tokens per credit (ceil, min 1) |
| `INITIAL_CREDITS` | usage | `10000` | Free credits on first touch (= 1,000,000 tokens) |
| `MAX_PURCHASES_PER_DAY_PER_USER` | usage | `3` | Per-user daily top-up cap; atomic, returns 429 when exceeded |
| `MAX_OUTPUT_TOKENS` | gateway | `8192` | Hard ceiling; per-tool caps sit at or below it |

> **Deterministic tests:** the BDD smoke suite asserts exact balances from a zero base, so bring the stack up with `make docker-up-smoke` (`INITIAL_CREDITS=0`).
