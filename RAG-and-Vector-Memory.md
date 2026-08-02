# 5. RAG & Vector Memory System

This is the part of TheTaleTribe that makes the AI feel like it's actually read your story instead of seeing it fresh every time. There are two complementary systems here — **ChapterRAG** (retrieval over your actual chapters and world-building) and **the Brain** (a lighter, always-on working memory of the current scene and your style). This doc explains both and how they fit together.

## The problem: you can't stuff a whole novel into every prompt

The naive approach to "AI that knows your story" is: on every chat message, read every chapter, every character, every place and plot from Firestore, and paste it all into the prompt. That works for a 3-chapter story. For a 60-chapter novel, it means sending 60 chapter bodies to the LLM on every single message — slow, expensive, and mostly irrelevant (the model doesn't need chapter 4 to answer a question about chapter 55).

The fix mirrors how a person actually remembers a long story: keep a small always-on summary in mind, and look up details only when they're relevant to the current question.

## System 1 — ChapterRAG: retrieval over your story's content

**Write path — cost is paid once, when you save something:**

```mermaid
flowchart LR
    Edit["You edit a chapter,<br/>character, place, or plot"]
    Trigger["Firestore trigger<br/>(onChapterWrite / onCharacterWrite / ...)"]
    Diff{"Did an embedded<br/>field actually change?"}
    Debounce["Debounced Cloud Task<br/>(fires ~300s later,<br/>collapses autosave bursts)"]
    Budget{"Under daily<br/>indexing budget?"}
    Chunk["Chunk into ~250-word<br/>windows, 40-word overlap"]
    Embed["Embed each chunk<br/>(gemini-embedding-001, 768-dim)"]
    Store["stories/{id}/chapter_chunks/{id}"]

    Edit --> Trigger --> Diff
    Diff -- "no (e.g. just updatedAt)" --> Skip["nothing happens"]
    Diff -- yes --> Debounce --> Budget
    Budget -- "over limit" --> SkipReturn["skip & return<br/>(no retry storm)"]
    Budget -- ok --> Chunk --> Embed --> Store
```

**Read path — cheap and flat, no matter how long the story is:**

```mermaid
flowchart LR
    Msg["Your chat message"]
    EmbedMsg["Embed the message once"]
    Query["find_nearest (cosine)<br/>on chapter_chunks"]
    TopK["Top 4 most relevant chunks"]
    Prompt["Added to the prompt<br/>alongside the slim roster"]

    Msg --> EmbedMsg --> Query --> TopK --> Prompt
```

Two design choices worth calling out:

- **The debounce window collapses autosave bursts.** If you're typing and autosaving every few seconds, every keystroke doesn't trigger a re-embed — all the saves in a ~300-second window get grouped into one re-index that reads whatever the *current* content is when it finally fires. Intermediate keystrokes are never embedded, and cost is paid once per real editing session, not once per autosave.
- **There's a daily indexing budget per user**, and going over it doesn't throw an error — the task just returns early. That matters because Cloud Tasks retries on thrown errors; a "budget exceeded" condition isn't a failure, so it shouldn't trigger a retry storm.

### Example: what gets retrieved

Ask the chat "how did Elena escape the tower?" and ChapterRAG doesn't send the whole book — it sends back something like:

```
[chapter 7, chunk 2] Elena pressed against the stone as the beam collapsed
behind her. The Archivist's warning finally made sense...

[chapter 7, chunk 3] She found the service stair Marcus had described,
three turns down from the east landing...
```

Only the passages that are actually about the tower escape — not the chapters about the marketplace or the epilogue.

## System 2 — The Brain: always-on working memory

Alongside ChapterRAG, a second and separate system called the **Brain** keeps track of things that are small enough to always include, plus two more layers that are retrieved the same way ChapterRAG retrieves chapter chunks — just from a different, smaller pool of documents (facts and past-event summaries the AI itself wrote down, rather than your actual prose).

| Layer | What it holds | Always included? |
|---|---|---|
| **Working** | Current scene, active characters, recent events, mood | ✅ always |
| **Procedural** | Your writing style/tone/POV preferences | ✅ always |
| **Semantic** | Facts and lore the AI has learned ("Elena's mother was an Archivist") | Retrieved — top 5 by relevance |
| **Episodic** | Summaries of past narrative events ("Elena discovered Marcus was an informant") | Retrieved — top 3 by relevance |

The Brain's semantic/episodic memory is a *separate, smaller pool of documents* from ChapterRAG's chapter chunks — filled by the AI *reflecting on its own responses* after the fact, rather than by chunking your prose directly. But it is **not a separate implementation**. Both systems go through one shared `VectorStore` primitive (embed → store → top-k via native Firestore `find_nearest`), against one embedding model and one vector dimension.

That consolidation was a deliberate rewrite, not the original design. The two started as independent code paths — and the memory side did its search the brute-force way, comparing a query against every stored fact one at a time, which is exactly the quietly-scaling cost this whole system exists to avoid. Collapsing them left one retrieval implementation, one failure mode, and one dimension contract instead of two of each that could drift apart. (The story of getting that wrong the first time is in [The Day Chat Got Faster](Blog-Rebuilding-How-AI-Reads-Your-Story) and [Teaching the AI to Remember](Blog-Teaching-the-AI-to-Remember).)

One consequence worth knowing: retrieval is native Firestore KNN **only**, with no brute-force fallback by design — an un-indexed query would read up to the whole collection per call. So if the vector index hasn't been provisioned or isn't `READY` yet, retrieval returns nothing rather than falling back to a scan, and chat degrades gracefully to the always-on layers instead of erroring. If the AI seems not to know about content you're sure you wrote, an unbuilt index is the first thing to check.

```mermaid
sequenceDiagram
    participant You
    participant Agent
    participant Brain
    participant LLM

    You->>Agent: "Write the scene where Elena opens the letter"
    Agent->>Brain: assemble() — fetch all 4 layers in parallel
    Note over Brain: Working + Procedural: always fetched<br/>Semantic + Episodic: top-k by similarity to your message
    Brain-->>Agent: assembled prompt context
    Agent->>LLM: full prompt (brain context + slim roster + chapter excerpts)
    LLM-->>Agent: response
    Agent-->>You: response (sent immediately)
    Note over Agent,Brain: AFTER the response is sent —<br/>reflect() runs in the background,<br/>updating all 4 layers with what just happened
```

Reflection runs **after** the response goes back to you, as a background task — it never adds latency to what you're waiting on, and if it fails, the failure is logged and swallowed rather than surfacing as an error.

## How it all layers into one prompt

```
=== WRITER STYLE & PREFERENCES ===   ← Brain: procedural (always)
Tone: melancholic, restrained
POV: third-person limited

=== CURRENT SCENE ===                 ← Brain: working (always)
Scene: Elena enters the abandoned library
Recent events: Marcus revealed he was working for the Order

=== RELEVANT FACTS & LORE ===         ← Brain: semantic (retrieved)
- Elena's mother was a former Archivist

=== RELEVANT PAST EVENTS ===          ← Brain: episodic (retrieved)
- Elena discovered Marcus was an informant

=== STORY EXCERPTS ===                ← ChapterRAG (retrieved)
[chapter 7] Elena pressed against the stone...

=== YOUR REQUEST ===
Write the scene where Elena finally opens the letter
```

## The one rule that keeps this from silently breaking

Every vector written by either system must match one expected dimension, checked once at startup (`verify_embedding_dimension`). If an embedding model ever changed without updating that check, mismatched vectors would silently score `0.0` similarity against everything — retrieval would look like it's working while quietly returning nothing useful.

By default a mismatch logs loudly rather than halting, so a developer running a smaller local model still gets a working service; setting `STRICT_EMBEDDING_DIM=true` turns it into a hard startup failure instead, which is what production wants. Either way the point is the same: the contract announces itself at boot, rather than being discovered weeks later by someone wondering why the AI "forgot everything."

## Cost, in one line

Both systems together add close to $0 in infrastructure. Embedding calls are billed like any other model call, but the expensive half — embedding your content — fires only once per edit, never once per chat message. On the read path, the message is embedded a single time per turn and that one vector is shared by every layer that needs it, rather than each doing its own. Everything after that is pure Firestore vector search — flat cost, regardless of how long your story gets.
