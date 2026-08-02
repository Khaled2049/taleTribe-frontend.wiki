# 1. Architecture Overview

TheTaleTribe is four separate services that each do one job well, talking to each other over HTTP. This doc is the map — read it first, then dive into the numbered docs that follow for the details of each piece.

## The four repos, in plain words

| Repo | What it is | Think of it as |
|---|---|---|
| `taleTribe-frontend` | React app + Firebase Functions | The building — what readers and writers actually touch |
| `taleTribe-agents` | Python FastAPI service on Cloud Run | The ghostwriter — assembles context and talks to the AI |
| `creditProxy` | Four Go microservices | The billing desk — meters every AI call so nobody (including the platform) overspends |
| `contracts` | A Solidity smart contract | The tip jar — splits crypto tips between reader and author on-chain |

Nothing calls an AI provider (Gemini, Claude, OpenAI) directly except creditProxy. Every other service is at least one hop removed from the actual model.

## The big picture

```mermaid
flowchart TB
    Browser["Browser<br/>React 19 + Vite"]

    subgraph FE["taleTribe-frontend"]
        Functions["Firebase Functions<br/>(HTTP + triggers + Cloud Tasks)"]
    end

    subgraph FS["Firestore"]
        StoryData["stories/{id}/*<br/>characters, places, plots, chapters"]
        Jobs["jobs/{id}"]
        Users["users/{uid}"]
    end

    subgraph AG["taleTribe-agents (Cloud Run)"]
        Agent["StoryAgent<br/>POST /agent/execute"]
    end

    subgraph CP["creditProxy (4 Go services)"]
        Gateway["gateway :8080"]
        Usage["usage :8081"]
        LLMProxy["llmproxy :8082"]
        Ledger["ledger :8083"]
    end

    LLM["Gemini / Claude / OpenAI / Ollama"]

    subgraph CH["contracts"]
        Tipping["TippingPlatform.sol"]
    end

    Browser -- "Firebase ID token" --> Functions
    Browser -- "direct reads/writes<br/>(firestore.rules gated)" --> FS
    Functions <--> FS
    Functions -- "Google OIDC" --> Agent
    Agent <--> FS
    Agent -- "HTTP" --> Gateway
    Gateway --> Usage
    Gateway --> LLMProxy
    Gateway --> Ledger
    LLMProxy --> LLM
    Browser -- "Wagmi / MetaMask" --> Tipping
```

## Following one request end to end

Take the most common action in the app: a reader sends a chat message about a story. Here's every hop:

```mermaid
sequenceDiagram
    actor Reader
    participant Browser
    participant Functions as Firebase Function<br/>(sendChatMessage)
    participant Agent as taleTribe-agents
    participant Gateway as creditProxy gateway
    participant LLM as Gemini

    Reader->>Browser: types a message, hits send
    Browser->>Functions: POST sendChatMessage {storyId, message}
    Functions->>Functions: verify Firebase ID token<br/>check story ownership<br/>check daily AI quota
    Functions->>Agent: POST /agent/execute<br/>{action: "chatWithContext", ...}
    Agent->>Agent: build context (see doc 5)
    Agent->>Gateway: POST /v1/generate {prompt, user_id}
    Gateway->>Gateway: reserve credits, call LLM, commit credits
    Gateway->>LLM: generate
    LLM-->>Gateway: response text
    Gateway-->>Agent: {response, usage}
    Agent-->>Functions: {response}
    Functions->>Functions: save both messages to Firestore
    Functions-->>Browser: {response}
    Browser-->>Reader: renders reply (via Firestore realtime listener)
```

Every box in that diagram is covered in more depth elsewhere in this folder:

- **Firestore shape** → [doc 2](Firestore-Data-Model)
- **The Functions ↔ Agent contract** → [doc 3](Frontend-Agents-Integration)
- **Long-running jobs (chapter generation)** → [doc 4](Async-Job-Pattern)
- **How context gets built** → [doc 5](RAG-and-Vector-Memory)
- **creditProxy internals** → [docs 6 & 7](creditProxy-Architecture)
- **Bring-your-own-key** → [doc 8](BYOK-Architecture)
- **Security layers** → [doc 9](Security-Model)
- **How it all ships** → [doc 10](Deployment-and-Infrastructure)

## Why four separate services instead of one big app

- **Independent scaling.** A traffic spike in AI chat shouldn't force the credit-metering service to scale too — they scale separately because they're separate Cloud Run services.
- **Independent failure.** If creditProxy's `ledger` service (the audit log) goes down, the `gateway` still serves requests — it just writes the audit event "fire and forget."
- **A hard boundary around money.** All LLM billing logic lives in one place (creditProxy) instead of being scattered across the app. That means there's exactly one place to look when asking "could this ever overspend?"
- **A hard boundary around the AI.** `taleTribe-agents` is the only thing that knows how to build a good prompt for a given action. The frontend never constructs prompts — it just asks for an action by name.
