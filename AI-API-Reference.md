# 11. How AI Is Used — API Reference

Every AI feature in TheTaleTribe is really **two APIs stacked on top of each other**: a public HTTP API the browser calls (Firebase Functions), and an internal action API that Functions calls on `taleTribe-agents` (`POST /agent/execute`, see [doc 3](Frontend-Agents-Integration)). This doc is the reference for both layers — every AI endpoint, every action, real request/response shapes, and the validation limits that actually apply. The Functions bundle also carries endpoints that touch no AI at all; those are listed at the end for completeness rather than documented in full.

## The two layers, and why a request touches both

```mermaid
flowchart LR
    Browser -->|"Firebase ID token"| Function["Firebase Function\n(public HTTP API)"]
    Function -->|"OIDC token"| Agent["taleTribe-agents\n/agent/execute\n(internal action API)"]
    Agent --> LLM["creditProxy → LLM"]
```

The **Function layer** is the surface the frontend actually calls, and it's where auth, story ownership, and quota checks happen — this page is its reference. The **action layer** is what `action_schemas.py` validates: a stricter, lower-level contract that only Functions (never the browser) ever call directly.

Every Function endpoint maps 1:1 to one agent action, and all of them are synchronous. Indexing has **no endpoint and no action** — it runs as a durable outbox consumer inside the agent service, covered in [doc 5](RAG-and-Vector-Memory).

## Common patterns across every AI endpoint

- **Auth**: `Authorization: Bearer <Firebase ID token>` — every AI endpoint requires it.
- **Ownership**: the `storyId` in the body must belong to the caller, or the Function returns `403`.
- **Quota**: platform (non-BYOK) users are checked against a daily cap; BYOK users skip this entirely (see [doc 8](BYOK-Architecture)). Over quota → `429`.
- **Errors** are always the same shape:
  ```json
  { "error": "quota_exceeded", "details": "Daily AI usage limit reached" }
  ```

---

## Story assistant

### `POST /assistantRun`

The assistant is a streaming, tool-calling run rather than a request/response
completion, so this endpoint answers with Server-Sent Events and not JSON. The
Function verifies the Firebase token, pins `userId` and the authorized
`storyId`, applies `checkAiAccess` (daily quota, or the caller's own BYOK
credentials), and relays the agent's stream without buffering it.

```json
// request
{
  "v": 1,
  "storyId": "abc123",
  "clientMessageId": "c-17",
  "message": { "role": "user", "parts": [{ "type": "text", "text": "who is the Archivist?" }] },
  "editorContext": { "chapterId": "ch-2", "persistedRevision": 7, "documentVersion": 12 }
}
```

```
// response — 200, text/event-stream
data: {"type":"run.started","runId":"..."}
data: {"type":"tool.call","name":"list_story_entities", ...}
data: {"type":"tool.result", ...}
data: {"type":"text.delta","text":"The Archivist is..."}
data: {"type":"usage","credits":6, ...}
data: {"type":"run.completed","finishReason":"stop"}
```

`userId` and `provider_config` are gateway-owned: a browser that sends either
has them overwritten, never merged. The full event and request schema is
generated from the agent's Pydantic models — see
`taleTribe-agents/assistant/schema/v1.json` and the matching TypeScript in
`packages/assistant-contracts`.

The run is bounded server-side: 4 model calls, 10 tool calls, 2048 output
tokens, 120s. Hitting a ceiling ends the run with an honest partial state
rather than silently truncating.

### `/help` — answered without a request

Typing `/help` (or `/?`) in the assistant panel produces a capability list in
the browser. It never reaches this endpoint, so it costs no quota, no credits
and no tokens, and it cannot describe a tool the run loop does not have.

The copy is generated, not hand-written: `taleTribe-agents/assistant/help.py`
is exported into `schema/v1.json` under `capabilities`, alongside the tool
argument schemas, and compiled into `CAPABILITIES` in
`packages/assistant-contracts`. A tool added without a matching capability
entry fails the agents test suite. Each entry's `gate` mirrors
`assistant.tools.available_tools`, so a capability behind a server flag is
listed only when that flag is on.

**Refusals** map to codes the browser renders as safe copy, never the upstream
body: 401 unauthenticated, 402 quota or credits exhausted, 403 story access
denied, 409 unsupported protocol version, 429 rate limited.

There is no chat session to clear. Transcripts are held in the panel's local
runtime for the life of the story workspace and are not persisted, so closing
the story is what "starts over" means.

---

## Brainstorming

### `POST /brainstormIdeas`

```json
// request
{ "storyId": "abc123", "type": "characters", "prompt": "a reluctant ally", "count": 5 }

// response — 200
{
  "ideas": [
    { "name": "Kestrel", "hook": "A smuggler who owes the villain a debt she can't repay" },
    { "name": "Odile", "hook": "..." }
  ]
}
```

`type` is one of `characters`, `plots`, `places`, `themes` at the Function layer; the agent's `idea_type` field accepts any string up to 10,000 characters — the enum is enforced where it matters (the UI), not duplicated as a hard constraint deeper in the stack. `count` defaults to 5 and is capped at **20** by the agent schema (`ge=1, le=20`) regardless of what's requested.

---

## In-editor writing assistance

### `POST /generateNextLines`

```json
// request
{ "storyId": "abc123", "content": "<p>The door creaked open.</p>", "cursorPosition": 28, "chapterId": "ch1" }

// response — 200
{ "suggestions": ["A cold draft slipped through the gap.", "Elena froze, listening.", "Nothing moved beyond it."] }
```

Always returns exactly 3 suggestions. The agent reads roughly 1,200 characters before the cursor and 300 after to build local context — it doesn't need the whole chapter for a continuation this short.

### `POST /enhanceText`

```json
// request
{ "storyId": "abc123", "action": "dialogue", "selectedText": "She said she was fine.", "chapterId": "ch1" }

// response — 200
{ "enhancedText": "\"I'm fine,\" she said, not looking up." }
```

`action` is one of `expand | dialogue | rewrite`. `selectedText` is capped at **5,000 characters** by the Function — the agent's own schema allows up to 10,000 (`MAX_PROMPT_CHARS`), but the Function's tighter limit is the one enforced in practice.

### `POST /enhanceWizardInput`

Used inside the story-creation wizard, not the main editor:

```json
{
  "action": "enhanceWizardInput",
  "parameters": { "type": "premise", "data": { "text": "a girl finds a magic letter" } },
  "user_id": "u1"
}
```

`type` is one of `premise | character | place | conflict | blueprint`.

### `POST /generateStoryChoices`

Powers the branching "co-write" mode:

```json
{
  "action": "generateStoryChoices",
  "parameters": {
    "storyId": "abc123",
    "mode": "continuation",
    "currentContent": "Elena stood at the threshold...",
    "turnCount": 2
  },
  "user_id": "u1"
}

// response
{
  "choices": [
    { "label": "Step inside", "sceneText": "..." },
    { "label": "Call out first", "sceneText": "..." },
    { "label": "Turn back", "sceneText": "...", "isFinal": true }
  ]
}
```

`mode` is `opening | continuation | ending` — `opening` additionally returns an `openingScene` field alongside `choices`.

### `POST /summarizeChapter`

```json
{ "action": "summarizeChapter", "parameters": { "storyId": "abc123", "content": "...", "chapterId": "ch3" } }

// response
{ "summary": "Elena discovers the Archivist's warning was a coded map to the East Tower." }
```

Used to keep a rolling summary so later chapters have continuity without re-reading full chapter bodies.

---

## Reading and writing story context

There is no Function endpoint for this. The editor reads and writes stories, chapters, characters, places, and plots **directly against the `story-data` HTTP API** (PostgreSQL) using the caller's Firebase ID token — no agent action, no LLM call, no Function hop. The agent service reads the same data independently from PostgreSQL when it builds a prompt ([doc 5](RAG-and-Vector-Memory)); `postgres_context.py` is its only context source, with no Firestore fallback.

---

## Indexing — internal only, no endpoint and no action

Indexing is **not** part of the action API. There is no `indexChapter`, `indexEntity`, `deleteChapterChunks` or `deleteEntityChunks` action — those were removed along with the Firestore vector path.

Instead, a content write that needs embeddings enqueues a row in story-data's `indexing_outbox` table. The agent service runs a durable consumer (`postgres_context.py`, enabled by `INDEXING_WORKER_ENABLED`) that claims those events, chunks the source text, and writes 768-dimension pgvector rows into `story_vector_chunks`. Nothing in the browser or the Functions layer participates.

The consumer meters embedding against a per-user daily ceiling (`MAX_INDEX_USAGE`, default 300) that is **separate from the AI chat quota** and applies to BYOK users too, since indexing always uses the platform embedder. Over budget, an event is deferred to the next UTC day rather than dropped — the index goes stale, but no write is ever lost. Deletes are never gated. Full flow in [doc 5](RAG-and-Vector-Memory).

---

## Everything else the AI service is not

Other endpoints live in the same Functions bundle but aren't part of the agent action API — they call no agent action and reach no LLM. Worth knowing they exist:

| Endpoint | What it actually is |
|---|---|
| `POST /generateCoverImage` | Calls **Replicate** directly (not creditProxy, not taleTribe-agents) |
| `GET /searchBooks` | Proxies to the **Google Books API** (book-club "book of the month" search) |
| `POST /getCreditBalance`, `POST /purchaseCredits` | Credit balance and top-up; proxy through the agent service to creditProxy ([doc 12](Token-Economics-and-Reservations)) |
| `POST /saveAiSettings`, `POST /deleteAiSettings`, `POST /validateAiKey` | BYOK key management — encrypt, remove, and test-call a user's own provider key ([doc 8](BYOK-Architecture)) |
| `POST /reserveStorageUpload` | Signed-URL issuance for image uploads |
| `onInviteApproved` | Firestore trigger, not an HTTP endpoint — sends the magic link when an invite is approved |

Competitions, the TALE ledger and story/chapter CRUD are **not** in this bundle at all; they are `story-data` endpoints.

---

## Quick reference

| Endpoint | Maps to action | Quota-gated |
|---|---|---|
| `assistantRun` | — (`POST /assistant/run`, not the action API) | ✅ (continuations exempt) |
| `brainstormIdeas` | `brainstormIdeas` | ✅ |
| `generateNextLines` | `generateNextLines` | ✅ |
| `enhanceText` | `enhanceText` | ✅ |
| `enhanceWizardInput` | `enhanceWizardInput` | ✅ |
| `generateStoryChoices` | `generateStoryChoices` | ✅ |
| `summarizeChapter` | `summarizeChapter` | ✅ |
| — (no endpoint) | story context reads/writes go straight to `story-data` | ❌ |
| — (no endpoint, no action) | indexing runs as an outbox consumer inside the agent service | Own indexing budget, not the AI quota |

Every AI endpoint is synchronous — the async job pattern and its `jobs` collection are gone.
