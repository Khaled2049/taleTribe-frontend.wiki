# 8. BYOK Architecture

BYOK — Bring Your Own Key — lets a user plug in their own Gemini, Claude, or OpenAI API key and use it directly instead of the platform's shared credits. This doc follows that key from where it's typed in to where it ends up being used, and exactly which billing steps it skips along the way.

## The mental model

Platform users draw from a shared, metered pool (see [doc 7](Credit-Reservation-Flow)). A BYOK user's requests skip that pool entirely — no reservation, no commit, no platform daily cap — and go straight to the provider using their own key, billed to them directly by Google/Anthropic/OpenAI at standard rates.

## Step 1 — saving a key

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Fn as Firebase Function
    participant ProviderAPI as Provider API
    participant Firestore

    User->>Browser: Settings → AI Provider<br/>picks provider, pastes key
    Browser->>Fn: validateAiKey({provider, apiKey})
    Fn->>ProviderAPI: lightweight test call
    ProviderAPI-->>Fn: 200 or 401
    Fn-->>Browser: {valid: true/false}

    alt key is valid
        Browser->>Fn: saveAiSettings({provider, apiKey, model})
        Fn->>Fn: AES-256-GCM encrypt<br/>(random IV each time)
        Fn->>Firestore: users/{uid}.aiSettings = {provider, model,<br/>encryptedApiKey, iv, authTag}
        Fn->>Firestore: users/{uid}.hasCustomAiProvider = true
    end
```

The key is **never stored in plaintext**. AES-256-GCM encryption uses a random 12-byte IV on every save, so encrypting the same key twice produces different ciphertext — there's no way to tell from the stored data whether two users happen to have the same key. `hasCustomAiProvider: true` is the one flag the rest of the app checks to know "this user is unlimited."

## Step 2 — using it on an actual AI call

```mermaid
sequenceDiagram
    actor User
    participant Fn as Firebase Function
    participant Agent as taleTribe-agents
    participant Gateway as creditProxy gateway
    participant LLMProxy as LLM Proxy
    participant Provider as Gemini/Claude/OpenAI

    User->>Fn: triggers an AI feature
    Fn->>Fn: checkAiAccess(userId)<br/>sees hasCustomAiProvider, decrypts key
    Fn->>Agent: POST /agent/execute<br/>{..., provider_config: {provider, api_key, model}}
    Agent->>Agent: set _byok_config ContextVar<br/>(scoped to this one request)
    Agent->>Gateway: POST /v1/generate<br/>{byok_provider, byok_api_key, byok_model, prompt}
    Note over Gateway: isBYOK = true → Redis is never touched
    Gateway->>LLMProxy: forward with byok_* fields
    LLMProxy->>LLMProxy: build a one-off provider client<br/>using the user's own key
    LLMProxy->>Provider: generate
    Provider-->>LLMProxy: response
    LLMProxy-->>Gateway: {output, usage}
    Gateway->>Gateway: (fire-and-forget) ledger: byok_generate
    Gateway-->>Agent: {byok: true, response}
    Agent->>Agent: reset ContextVar in a finally block
```

The `ContextVar` detail matters: it's Python's async-safe way of stashing "this one request's provider config" without it leaking into a concurrent request from a different user on the same process. It's set right before the call and reset in a `finally` block, so it's cleaned up even if something throws.

## What gets skipped, side by side

```mermaid
flowchart LR
    subgraph BYOK["BYOK request"]
        direction TB
        b1["✓ Firestore: read encrypted key + story context"]
        b2["✓ ContextVar: set + read + reset"]
        b3["✗ Redis: never touched — no reservation"]
        b4["✓ Postgres: one byok_generate audit row"]
    end
    subgraph Platform["Platform-credit request"]
        direction TB
        p1["✓ Firestore: read story context only"]
        p2["✗ ContextVar: never set"]
        p3["✓ Redis: reserve → commit (or release on failure)"]
        p4["✓ Postgres: reserved + committed rows"]
    end
    style b3 fill:#f8d7da,stroke:#dc3545
    style p2 fill:#f8d7da,stroke:#dc3545
```

Both paths still write an audit row — every AI call is accounted for somewhere — but only the platform path ever touches a credit balance.

## Picking the right provider client

`llmproxy` decides which client to build per-request:

```mermaid
flowchart TD
    A{"byok_provider +\nbyok_api_key present?"} -->|yes| B["newProviderFromBYOK(req)"]
    A -->|no| C["server-wide default provider\n(LLM_PROVIDER env var)"]
    B --> D{provider value}
    D -->|gemini| E[GeminiProvider]
    D -->|openai| F[OpenAIProvider]
    D -->|anthropic / claude| G[AnthropicProvider]
    D -->|anything else| H["400 Bad Request"]
```

If `byok_model` is omitted, each provider falls back to a sensible default (e.g. `gemini-2.5-flash` for Gemini) rather than failing outright.

## What lives where, for reference

| Store | What it holds for BYOK | Lifetime |
|---|---|---|
| Firestore `users/{uid}.aiSettings` | Encrypted key, provider, model | Permanent, until the user deletes it |
| Python `ContextVar` | Decrypted key, in memory only | One request |
| Redis | Nothing — BYOK never reserves | n/a |
| Postgres `ledger_events` | One `byok_generate` row per call | Permanent audit trail |

## Why bother with BYOK at all

Two reasons, one for users and one for the platform: users who want a specific model, higher rate limits, or simply don't want to share a quota get one by paying their own provider directly. And for the platform, every BYOK request is effectively free — it costs nothing but a Firestore read and a small audit write, which is a meaningful release valve for the heaviest users without needing to raise the shared platform's daily cap.
