# 2. Firestore Data Model

Firestore is the single source of truth for everything a user creates — stories, chapters, characters, comments, book clubs. This doc walks through the shape of that data and how access is controlled.

## Why Firestore

Firestore gives TheTaleTribe two things "for free" that would otherwise be a lot of work to build: **real-time listeners** (the browser can subscribe to a document and get pushed updates the instant it changes — that's how chat messages and job progress show up without polling) and **per-document security rules** (access control lives next to the data, not scattered across backend code).

## The core tree

```
stories/{storyId}
  ├── characters/{id}        soul, personality, voice, backstory, relationships[]
  ├── places/{id}             description, atmosphere, geography, history
  ├── plots/{id}               events[] (name, content, tension, pacing, linked character/place ids)
  ├── chapters/{id}            content, title, summary, order, chapterNumber
  ├── chapter_chunks/{id}      vector-embedded text chunks (chapters + entities) — see doc 5
  ├── working_memory/state     current scene, active characters, mood
  ├── semantic_memory/{id}     long-term facts, embedded — see doc 5
  └── episodic_memory/{id}     summarized past events, embedded — see doc 5

  chapters/{chapterId}/comments/{id}
    └── likes/{userId}

jobs/{jobId}                  top-level collection — async work tracker, see doc 4

users/{uid}
  ├── aiSettings               BYOK provider + encrypted key — see doc 8
  ├── readingProgress/{storyId} chapterIndex, scrollPercent, lastReadAt
  ├── procedural_memory/global tone, style, POV preferences
  └── storyCount, aiUsage, indexUsage  (quota counters)

bookClubs/{clubId}
  ├── members[], bookOfTheMonth, readingSchedule, discussionPrompts, polls
  └── messages/{id}           real-time club chat

competitions/{id}
  └── participants/{uid}
```

A story document also carries a small `chapterIndex` array — just chapter titles and numbers, not full text. That denormalized roster is what lets chat answer "what's this story about?" without reading every chapter body. More on why that matters in [doc 5](RAG-and-Vector-Memory).

## Example: a character document

```json
// stories/abc123/characters/elena
{
  "name": "Elena",
  "age": 27,
  "soul": "Driven by guilt over her mother's disappearance",
  "personality": "Guarded, sharp-tongued, secretly sentimental",
  "voice": "Short sentences. Deflects with sarcasm when scared.",
  "backstory": "Raised by her aunt after her mother vanished during the Winter Festival.",
  "affiliations": ["The Archive"],
  "relationships": [
    { "characterId": "marcus", "type": "rival" }
  ],
  "updatedAt": "2026-06-01T14:22:00Z"
}
```

Only `soul`, `personality`, `voice`, `backstory`, `affiliations`, and `relationships` are **embedded fields** — they feed the AI's memory. Editing `updatedAt` alone (an autosave heartbeat) does *not* trigger a re-embed. That distinction is enforced by a signature diff in the frontend's Firestore trigger, and it's the difference between "the AI actually cares about this field" and "this field just tracks bookkeeping."

## Nested comments, the simple way

Comments look nested in the UI (replies to replies, three levels deep) but in Firestore they're a **flat collection** — every comment is a sibling document with a `parentId` field pointing at its parent:

```json
// stories/abc123/chapters/ch1/comments/c9
{ "id": "c9", "parentId": null, "text": "Loved this chapter!" }

// stories/abc123/chapters/ch1/comments/c14
{ "id": "c14", "parentId": "c9", "text": "Same, the ending got me." }
```

The UI reconstructs the tree client-side: `replies = allComments.filter(c => c.parentId === comment.id)`. This is simpler than Firestore's native subcollection nesting and just as fast to query, because every comment for a chapter is fetched in one request regardless of depth.

## Access control lives in the rules, not the backend

`firestore.rules` is the actual security boundary for anything the browser talks to directly (as opposed to going through a Firebase Function). A simplified example of the pattern used throughout:

```js
match /stories/{storyId} {
  allow read: if resource.data.isPublic == true || request.auth.uid == resource.data.userId;
  allow create: if request.auth.uid == request.resource.data.userId
                && userStoryCount(request.auth.uid) < 100;

  match /characters/{characterId} {
    allow read, write: if request.auth.uid == get(/databases/$(database)/documents/stories/$(storyId)).data.userId;
  }
}
```

Two things worth calling out:

- **The 100-story cap is enforced in the rule itself**, reading a denormalized `storyCount` off the user document rather than counting all of a user's stories on every write (which would be slow and expensive).
- **Some collections have no rule at all** — `chapter_chunks`, `semantic_memory`, and `episodic_memory` aren't matched anywhere in `firestore.rules`, which means Firestore's default-deny kicks in: no client can read or write them directly. Only the backend, using the Admin SDK (which bypasses rules entirely), touches them. That's deliberate — those collections hold vector embeddings derived from a user's own content, and there's no reason a browser ever needs direct access.

## Why this shape works well

- **Subcollections mirror the UI.** A story's characters, places, and plots each get their own subcollection because the editor has separate tabs for each — the data model and the UI model are the same shape.
- **Denormalized counters avoid expensive reads.** `storyCount`, `aiUsage`, and `indexUsage` all live directly on the user document so a rule or a quota check is a single cheap document read, not a collection scan.
- **The backend never trusts the client for money-relevant fields.** Anything that affects billing or quota (credit balances, usage counters) is written only by Cloud Functions or taleTribe-agents using the Admin SDK — never by a rule that says "the client can write this."
