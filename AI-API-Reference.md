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

Almost every Function endpoint maps 1:1 to one agent action. One (`generateChapter`) goes through the [async job pattern](Async-Job-Pattern) first. A few actions (`indexChapter`, `indexEntity`, `deleteChapterChunks`, `deleteEntityChunks`) have **no public endpoint at all** — they're only ever called by Cloud Tasks workers, covered in [doc 5](RAG-and-Vector-Memory).

## Common patterns across every AI endpoint

- **Auth**: `Authorization: Bearer <Firebase ID token>` — every AI endpoint requires it.
- **Ownership**: the `storyId` in the body must belong to the caller, or the Function returns `403`.
- **Quota**: platform (non-BYOK) users are checked against a daily cap; BYOK users skip this entirely (see [doc 8](BYOK-Architecture)). Over quota → `429`.
- **Errors** are always the same shape:
  ```json
  { "error": "quota_exceeded", "details": "Daily AI usage limit reached" }
  ```

---

## Chapter generation — the async one

This is the "slow" endpoint — it returns a job immediately rather than the finished content. Full mechanics in [doc 4](Async-Job-Pattern); here's just the contract.

### `POST /generateChapter`

```json
// request
{ "storyId": "abc123", "chapterNumber": 4 }

// response — 202
{ "jobId": "job_1c88", "status": "queued" }
```

Underlying action: `generateChapter` — the full parameter set the agent actually receives is richer than what the browser sends. The Cloud Tasks worker fills in continuity context before calling the agent:

```json
// what generateChapterTask sends to POST /agent/execute
{
  "action": "generateChapter",
  "parameters": {
    "storyId": "abc123",
    "chapterNumber": 4,
    "order": 4.0,
    "prevChapter": { "chapterNumber": 3, "title": "The Escape", "content": "…truncated to 8,000 chars…" },
    "nextChapter": null,
    "plotContext": "Elena must decide whether to trust the Archivist…"
  }
}
```

`prevChapter`/`nextChapter` content is capped at **8,000 characters** even though the field is optional — a defensive ceiling so a misbehaving caller can't balloon the prompt (and the bill) by stuffing an entire neighboring chapter in.

Note that two different limits bound this endpoint, at two different layers and in two different units. The 8,000-character cap above is on the neighbor context going *into* the prompt, enforced by the agent's schema. Separately, the Cloud Tasks worker clamps the chapter coming *back out* to **5,000 words** before writing it to Firestore, matching the frontend's own word limit — so a runaway generation can't bloat the document, or the prompts that later feed it back as neighbor context.

---

## Chat

### `POST /sendChatMessage`

```json
// request
{ "storyId": "abc123", "chatId": "chat_1", "message": "who is the Archivist?" }

// response — 200
{
  "response": "The Archivist is a mysterious figure who first appears...",
  "chatId": "chat_1",
  "contextUsed": { "chapters": 2, "characters": 3, "plots": 1, "places": 0 }
}
```

`contextUsed` tells you exactly how much of the story the answer actually drew on — useful for debugging "why doesn't it know about X" (check if the relevant chapter/character shows up here at all; if not, see [doc 5](RAG-and-Vector-Memory) on why retrieval might have missed it).

Underlying action: **`chatWithContext`**

```json
{
  "action": "chatWithContext",
  "parameters": {
    "storyId": "abc123",
    "message": "who is the Archivist?",
    "chatHistory": [
      { "role": "user", "content": "tell me about Elena" },
      { "role": "assistant", "content": "Elena is..." }
    ]
  },
  "user_id": "firebase-uid"
}
```

`message` is capped at **100,000 characters** at the agent layer (`MAX_CONTENT_CHARS`) — though in practice `sendChatMessage` itself caps it much lower (5,000 characters) before it ever reaches the agent. That's a deliberate two-layer limit: the Function's tighter cap is the one that actually matters day to day; the agent's looser cap is a backstop in case some other caller ever talks to it directly.

To start over, `clearChatSession` calls the **`clearMemory`** action — pure Firestore, no LLM call:

```json
{ "action": "clearMemory", "parameters": { "storyId": "abc123", "userId": "u1" } }
```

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

### `POST /brainstormCharacter`

```json
// request
{ "storyId": "abc123", "role": "antagonist", "archetype": "fallen mentor" }

// response — 200
{
  "name": "Marcus",
  "soul": "Believes betrayal was the only way to save everyone",
  "personality": "Charismatic, controlled, quietly grieving",
  "backstory": "..."
}
```

### `POST /brainstormPlot`

```json
// request
{ "storyId": "abc123", "plotType": "twist" }

// response — 200
{ "title": "The letter was a forgery", "description": "...", "impact": "Recontextualizes chapters 3-7" }
```

`plotType` defaults to `"conflict"` if omitted; the Function layer's documented enum is `conflict | twist | subplot | development`.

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

There is no Function endpoint for this. The editor reads and writes characters, places, and plots **directly against Firestore**, governed by `firestore.rules` (see [doc 2](Firestore-Data-Model)) — no agent action, no LLM call, no Function hop. The agent service reads the same collections independently when it builds a prompt ([doc 5](RAG-and-Vector-Memory)).

---

## Indexing — internal only, no public endpoint

`indexChapter`, `indexEntity`, `deleteChapterChunks`, and `deleteEntityChunks` have no public HTTP endpoint at all, because the browser never calls them — only Cloud Tasks workers do, in response to Firestore triggers. Full flow in [doc 5](RAG-and-Vector-Memory); the raw action shape:

```json
{
  "action": "indexEntity",
  "parameters": {
    "storyId": "abc123",
    "kind": "character",
    "entityId": "elena",
    "data": { "soul": "...", "personality": "...", "backstory": "..." }
  }
}
```

---

## Everything else the AI service is not

Other endpoints live in the same Functions bundle but aren't part of the agent action API — they call no agent action and reach no LLM. Worth knowing they exist:

| Endpoint | What it actually is |
|---|---|
| `POST /generateCoverImage` | Calls **Replicate** directly (not creditProxy, not taleTribe-agents) |
| `GET /searchBooks`, `GET /getBookDetails` | Proxies to the **Google Books API** (book-club "book of the month" search) |
| `POST /joinCompetition` | Pure Firestore transaction — no AI involved |
| `POST /authenticate` | Firebase Auth REST proxy |
| `GET /getJobStatus/{jobId}`, `POST /getStoryJobs` | Job polling — the fallback when a Firestore listener isn't convenient ([doc 4](Async-Job-Pattern)) |
| `POST /getCreditBalance`, `POST /purchaseCredits` | Credit balance and top-up; proxy through the agent service to creditProxy ([doc 12](Token-Economics-and-Reservations)) |
| `POST /saveAiSettings`, `POST /deleteAiSettings`, `POST /validateAiKey` | BYOK key management — encrypt, remove, and test-call a user's own provider key ([doc 8](BYOK-Architecture)) |
| `POST /reserveStorageUpload` | Signed-URL issuance for image uploads |
| `POST /createUserByAdmin`, `POST /setUserAdmin` | Admin-only account management |

---

## Quick reference

| Endpoint | Maps to action | Sync/Async | Quota-gated |
|---|---|---|---|
| `generateChapter` | `generateChapter` | Async (job) | ✅ |
| `sendChatMessage` | `chatWithContext` | Sync | ✅ |
| `clearChatSession` | `clearMemory` | Sync | ❌ (no LLM call) |
| `brainstormIdeas` | `brainstormIdeas` | Sync | ✅ |
| `brainstormCharacter` | `brainstormCharacter` | Sync | ✅ |
| `brainstormPlot` | `brainstormPlot` | Sync | ✅ |
| `generateNextLines` | `generateNextLines` | Sync | ✅ |
| `enhanceText` | `enhanceText` | Sync | ✅ |
| `enhanceWizardInput` | `enhanceWizardInput` | Sync | ✅ |
| `generateStoryChoices` | `generateStoryChoices` | Sync | ✅ |
| `summarizeChapter` | `summarizeChapter` | Sync | ✅ |
| — (no endpoint) | story context reads/writes go straight to Firestore | — | ❌ |
| — (Cloud Tasks only) | `indexChapter` / `indexEntity` / `deleteChapterChunks` / `deleteEntityChunks` | Async, invisible to the user | Own indexing budget, not the AI quota |

Every ✅ row can also be called with `provider_config` attached (BYOK) — see [doc 8](BYOK-Architecture) for exactly what changes when it is.
