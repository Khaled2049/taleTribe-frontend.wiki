# 3. Frontend ↔ Agents Integration

Firebase Functions never build an AI prompt themselves — they ask `taleTribe-agents` to run a named **action** and hand back a result. This doc covers that contract: the single endpoint, the full menu of actions, and how the two services authenticate to each other.

## One endpoint, many actions

The one-shot AI features in TheTaleTribe — brainstorming, next lines, text
enhancement, story choices, chapter summaries — go through the same HTTP call.
(The story assistant is the exception: it streams, so it has its own endpoint,
`POST /assistant/run` — see [the AI API reference](AI-API-Reference).)

```
POST /agent/execute
{
  "action": "enhanceText",
  "parameters": { "storyId": "abc123", "selectedText": "the room was cold" },
  "user_id": "firebase-uid",
  "provider_config": null
}
```

`agent.py::execute_action` reads the `action` field and dispatches to the right tool. `parameters` is validated against a strict Pydantic schema per action (`action_schemas.py`) before anything else runs — an unrecognized field or wrong type is rejected with a 422 before it ever reaches the LLM.

Response shape is always the same envelope, success or failure:

```json
{ "success": true, "data": { "response": "The room held its cold like a grudge." }, "error": null }
{ "success": false, "data": null, "error": { "code": "STORY_NOT_FOUND", "message": "..." } }
```

## The full action registry

| Action | What it does | Calls the LLM? |
|---|---|---|
| `generateChapter` | Write a full chapter | ✅ |
| `brainstormIdeas` / `brainstormCharacter` / `brainstormPlot` | Ideation | ✅ |
| `generateNextLines` | 3 continuation suggestions at the cursor | ✅ |
| `enhanceText` / `enhanceWizardInput` | Rewrite/expand selected text | ✅ |
| `generateStoryChoices` | Branching choices for co-writing | ✅ |
| `summarizeChapter` | Rolling chapter summary | ✅ |
| `indexChapter` / `indexEntity` | Chunk + embed content for retrieval | ⚙️ embedding only, no generation |
| `deleteChapterChunks` / `deleteEntityChunks` | Remove stale vectors on delete/edit | ❌ pure Firestore |
| `clearMemory` | Reset a chat session's memory | ❌ pure Firestore |

The ⚙️/❌ actions exist because not every hop into the agent service needs an LLM — indexing and cleanup are pure data operations that just happen to live in the same service, because they need the same embedding model and Firestore client that the generation actions use.

## How the two services authenticate to each other

`taleTribe-agents` is not reachable from the browser at all. In production it's protected two ways:

```mermaid
sequenceDiagram
    participant FN as Firebase Function
    participant GCP as Google IAM
    participant Agent as taleTribe-agents<br/>(Cloud Run)

    FN->>GCP: request an identity token<br/>(GoogleAuth.getIdTokenClient)
    GCP-->>FN: signed OIDC token,<br/>audience = agent service URL
    FN->>Agent: POST /agent/execute<br/>Authorization: Bearer <OIDC token>
    Agent->>Agent: _verify_internal_token()<br/>checks signature + audience + caller email
    alt token valid and caller allowlisted
        Agent-->>FN: 200 { success, data }
    else invalid or unrecognized caller
        Agent-->>FN: 401
    end
```

1. **Cloud Run IAM** — the agent service only accepts calls carrying a valid Google-signed identity token.
2. **A caller allowlist inside the app** — `_verify_internal_token` additionally checks the token's `email` claim against the expected Firebase Functions service account, so even another valid GCP identity in the same project can't call it unless explicitly allowed.

Locally (emulator / `localhost`), this whole dance is skipped — the Function just calls `http://localhost:8000` directly with no token, which is why local dev needs no GCP credentials to run the AI flows end to end.

## The client wrapper: retries and timeouts

Functions never call the agent with a bare `fetch`. They go through `callAgent` / `callAgentWithRetry` in `functions/src/agentService.ts`:

- **`callAgent`** enforces a **300-second abort timeout** — long enough for a full chapter generation, short enough that a hung agent request doesn't hold a Function open forever.
- **`callAgentWithRetry`** wraps that with **3 attempts and exponential backoff** (1s → 2s → 4s), so a transient Cloud Run cold start or network blip doesn't surface as a user-facing error.

```ts
// simplified
const result = await callAgentWithRetry("generateChapter", {
  storyId, chapterNumber, order, prevChapter, nextChapter,
});
```

## Why this shape, and not a shared library

It would be possible to import agent logic directly into the Functions codebase instead of calling it over HTTP. Two reasons that's the wrong call here:

- **Different runtimes.** The agent needs Python's ML ecosystem (`sentence-transformers`, embedding models); Functions are TypeScript. A shared library would mean cross-language FFI or duplicating logic — both worse than an HTTP boundary.
- **Independent deploys and scaling.** Chapter generation is CPU/memory-heavier and slower than a typical Function invocation. Running it as its own Cloud Run service means it can scale (and be resource-limited) independently of the rest of the Functions bundle.
