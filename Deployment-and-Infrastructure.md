# 10. Deployment & Infrastructure

Four repos, four deploy pipelines, one shared philosophy: keyless auth, infrastructure as code, and scale-to-zero wherever the traffic pattern allows it. This doc covers how each piece actually ships.

## The shared pattern across all three GCP-hosted repos

```mermaid
flowchart LR
    Push["git push to main"] --> WIF["Workload Identity Federation\n(GitHub OIDC → short-lived GCP token,\nno service account keys stored)"]
    WIF --> Build["Build Docker image(s),\ntag with git SHA"]
    Build --> Secrets["Sync secrets into\nGCP Secret Manager"]
    Secrets --> TF["terraform apply\n(GCS-backed state)"]
    TF --> Health["Health-check the\ndeployed service"]
```

Every repo (`taleTribe-frontend`, `taleTribe-agents`, `creditProxy`) follows this same shape, with its own Terraform state prefix in a shared GCS bucket so the three don't interfere with each other.

## taleTribe-frontend

Deploys via Firebase CLI, wired up from Terraform-managed secrets:

```
Push to main
  → Terraform applies infra + secret wiring
  → yarn build (Vite, with VITE_* build-time secrets baked in)
  → firebase deploy --only hosting,functions,firestore:rules,firestore:indexes,storage
```

The build-time `VITE_*` secrets (Firebase config, the tipping contract address, chain ID) get compiled directly into the static bundle — they're not runtime secrets, since anything in a browser bundle is inherently public. Runtime-only secrets (SMTP credentials, the Replicate API token) go through Secret Manager instead, since Cloud Functions can read them without ever exposing them to the browser.

## taleTribe-agents

A single Cloud Run service, `us-central1`, always built for `linux/amd64` (Docker images built for `arm64` on Apple Silicon dev machines would otherwise cause an architecture mismatch on the CI runner). Two dependency profiles exist for one reason: local development wants the full ML stack (`requirements.txt`, including `torch`/`diffusers` for local image generation); production wants a slim image (`requirements-prod.txt`) since local image generation is disabled there anyway (`ENABLE_LOCAL_IMAGE_GENERATION=false`).

## creditProxy — four Cloud Run services, tuned individually

This is the most deliberately-tuned deployment in the stack, because it's the one place cost and correctness both matter most.

| Decision | Why |
|---|---|
| Gateway: `min_instances = 1`; others: `0` | Cloud Run v2 can lose its frontend routing when a service scales fully to zero and back, surfacing as a stray 404 instead of your app. One warm gateway instance avoids that for ~$2–4/month. |
| `cpu_idle = true` | CPU is only billed while actually processing a request, not while idling between them — roughly halves cost at low-to-medium traffic. |
| `llmproxy` concurrency capped at 10 | Each request can take 5–30 seconds (an outbound LLM call). Cloud Run's default of 80 concurrent requests per instance would queue dozens of slow requests behind each other; capping low means Cloud Run scales out sooner instead. |
| Upstash Redis instead of Cloud Memorystore | Memorystore needs a VPC connector (~$45/month in always-on VMs) to be reachable from serverless Cloud Run. Upstash speaks HTTPS/TLS directly — no VPC needed, and its free tier covers early traffic. |
| Neon Postgres instead of Cloud SQL | Cloud SQL's smallest tier is ~$9.47/month and can't pause. The ledger only needs Postgres for an append-only audit table — a perfect fit for Neon, which scales to zero and auto-pauses after 5 minutes idle. |
| Images tagged by git SHA, never `:latest` | Cloud Run only creates a new revision when the image tag changes. Reusing `:latest` risks a push that silently doesn't roll out new code. |

Approximate monthly cost at low traffic: **$2–4**, almost entirely the one warm gateway instance — everything else scales to zero and stays inside free tiers.

```mermaid
flowchart TB
    subgraph "Cost at idle"
        G["Gateway: ~$2-4/mo\n(1 warm instance)"]
        U["Usage: $0\n(scales to zero)"]
        L["LLM Proxy: $0\n(scales to zero)"]
        Le["Ledger: $0\n(scales to zero)"]
        R["Upstash Redis: $0\n(free tier)"]
        N["Neon Postgres: $0\n(free tier, auto-pause)"]
    end
```

## contracts

Deployed separately from the GCP services, via a Foundry script (`forge script`) against whatever chain is configured in `.env` — not part of the GitHub Actions pipeline above, since a contract deploy is a manual, deliberate, rarely-repeated action rather than something that should fire on every push to `main`.

```bash
bun run deploy:whoami      # confirm deployer address, chain, balance before touching anything real
bun run deploy             # dry run
bun run deploy:broadcast   # actually send the transaction
```

The exported ABI (`abi/TippingPlatform.abi.json`) is what both the frontend and any other consumer use to talk to the deployed contract — nobody hand-writes the interface.

## Why keyless CI/CD everywhere

Every pipeline authenticates to GCP the same way: GitHub Actions presents its own OIDC token, which GCP's Workload Identity Federation exchanges for a short-lived credential scoped to exactly the roles that pipeline needs (e.g. "deploy Cloud Run services as this one service account" — not "administer the whole project"). The alternative — a long-lived service account JSON key stored as a GitHub secret — is a standing target that doesn't expire and that, if leaked, works forever until someone notices and manually revokes it. WIF removes that entire class of risk by never having a long-lived key to leak in the first place.

## Skipping deploys that don't need one

All three GCP pipelines ignore pushes where only `.md` files change — a documentation edit shouldn't trigger a multi-minute build-and-deploy cycle. This is a small thing, but it's the kind of detail that keeps a CI pipeline cheap and fast enough that nobody's tempted to bypass it.
