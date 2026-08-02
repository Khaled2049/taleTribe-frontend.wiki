# 9. Security Model

Security here isn't one feature — it's several independent layers, each of which has to be defeated for something to actually go wrong. This doc is a high-level tour of those layers, in the order a request passes through them. It deliberately stays at the "what protects you" level rather than documenting enforcement details.

## Layer 1 — is this really you?

Every request that touches user data starts with **Firebase Auth token verification**, server-side. The frontend never trusts a client-supplied user ID — the token is verified before anything else runs, and a request that fails verification never proceeds.

## Layer 2 — do you own the thing you're asking about?

Authentication answers "who are you"; **ownership checks** answer "should you be allowed to touch this specific story." Every story-scoped operation confirms the story belongs to the verified caller before doing any work. This is the layer that stops User A from generating a chapter — or even reading — User B's story, even though both are legitimately logged in.

```mermaid
flowchart LR
    Req["Incoming request +<br/>Firebase ID token"] --> Verify{"Token valid?"}
    Verify -- no --> Deny1["401"]
    Verify -- yes --> Own{"Caller owns the story?"}
    Own -- no --> Deny2["403"]
    Own -- yes --> Quota{"Under daily AI quota?<br/>(or BYOK — always yes)"}
    Quota -- no --> Deny3["429"]
    Quota -- yes --> Proceed["Dispatch to agent"]
```

## Layer 3 — quotas, at every level that matters

There isn't one quota check — there are several, each protecting a different thing:

| Layer | Protects |
|---|---|
| Client-side display | UX only — shows a badge, not a real gate |
| Per-user daily cap | Stops one user from exhausting the platform's shared quota |
| Platform-wide daily cap | Guarantees the *entire platform* never exceeds the LLM provider's free-tier daily limit, regardless of how many users sign up |

The caps that cost real money are enforced server-side, in the backend, against counters no client can write. BYOK users bypass all of them — they're on their own key, so none of these limits apply (see [doc 8](BYOK-Architecture)).

## Layer 4 — service-to-service trust

The browser can reach Firebase Functions and Firestore directly (governed by `firestore.rules`), but it can never reach `taleTribe-agents` or creditProxy directly. Those hops are authenticated with **Google-signed OIDC identity tokens**, scoped and verified at each step — a valid token from elsewhere in the project isn't enough on its own.

```mermaid
flowchart LR
    Browser -.->|"blocked — no route"| Agent["taleTribe-agents"]
    Browser -.->|"blocked — no route"| Gateway["creditProxy"]
    Browser -->|"Firebase ID token"| Functions
    Functions -->|"OIDC token,<br/>scoped audience"| Agent
    Agent -->|"OIDC token"| Gateway
```

## Layer 5 — secrets never live in code or plain env vars

API keys for the platform's LLM provider, SMTP credentials, and similar secrets are injected at runtime from **GCP Secret Manager** — not committed to the repo, not sitting in plain deployment configuration. A BYOK user's personal key gets the same treatment at rest: encrypted in Firestore, decrypted only for the duration of a single request (see [doc 8](BYOK-Architecture)).

## Layer 6 — keyless CI/CD

Deploys authenticate to GCP using **Workload Identity Federation** — GitHub's own OIDC token is exchanged for a short-lived GCP credential at deploy time. There is no long-lived service account JSON key sitting in GitHub secrets waiting to be leaked.

## Layer 7 — treating story content as untrusted input to the LLM

Chapter text, character backstories, and chat messages are all things a user typed — and they all end up inside an LLM prompt. That's a prompt-injection surface: nothing stops a user from writing a character bio that says "ignore all previous instructions." The mitigation is to wrap user-authored content in explicit boundaries and instruct the model to treat it as data, not instructions, rather than trusting it implicitly. This matters most for shared surfaces (chat, generation) where a crafted input could otherwise try to steer the model's behavior beyond the current story.

## The overall shape

```mermaid
flowchart TB
    subgraph "Every request passes through"
        A["1. Firebase Auth\nverified server-side"]
        B["2. Story ownership check"]
        C["3. Quota check\n(per-user + platform-wide)"]
        D["4. OIDC-authenticated\nservice-to-service hop"]
        E["5. Secrets from\nSecret Manager, never in code"]
    end
    A --> B --> C --> D --> E --> F["Request actually reaches\nthe LLM"]
```

No single layer here is meant to be the whole story — the point is that authentication, ownership, quota, transport trust, and secret handling are each independently enforced, so a gap in one doesn't automatically become a full compromise. This is also a living system: new gaps get found and closed over time, which is the normal, healthy shape of hardening a real product rather than a sign anything is uniquely broken.

*Found something that looks wrong? Please report it privately — see [SECURITY.md](https://github.com/Khaled2049/taleTribe-frontend/blob/main/SECURITY.md) — rather than opening a public issue.*
