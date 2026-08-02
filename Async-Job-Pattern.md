# 4. The Async Job Pattern

Chapter generation can take longer than a browser is willing to wait on a single HTTP request. Rather than block, TheTaleTribe fires the work off in the background and lets the client watch a Firestore document for progress. This is the same pattern used anywhere an AI operation is "long."

## The problem this solves

A typical HTTP request needs to finish in a few seconds or the browser (and any proxy in between) starts timing out. Generating a full chapter — building context, calling the LLM, writing the result — can take much longer than that, especially under retries. Blocking the request until it's done is fragile. Returning immediately and letting the client poll or listen for completion is not.

## The job document

`jobs/{jobId}` is a top-level Firestore collection (not nested under a story) whose whole purpose is to answer one question: **how far along is this piece of work?**

```mermaid
stateDiagram-v2
    [*] --> queued: createJob()
    queued --> processing: Cloud Task picked up
    processing --> processing: progress 10 → 30 → 70
    processing --> completed: success, result written
    processing --> failed: error recorded
    completed --> [*]
    failed --> [*]
```

Example document over its lifetime:

```json
// jobs/job_9f2a — right after creation
{ "type": "generateChapter", "status": "queued", "progress": 0, "storyId": "abc123", "userId": "u1" }

// jobs/job_9f2a — mid-flight
{ "status": "processing", "progress": 30 }

// jobs/job_9f2a — done
{
  "status": "completed",
  "progress": 100,
  "result": { "storyId": "abc123", "chapterId": "ch4", "chapterNumber": 4, "title": "The Letter" }
}
```

## The full round trip

```mermaid
sequenceDiagram
    actor Writer
    participant Browser
    participant GC as generateChapter (HTTP Function)
    participant Jobs as jobs/{id}
    participant Tasks as Cloud Tasks
    participant Worker as generateChapterTask
    participant Agent as taleTribe-agents

    Writer->>Browser: clicks "Generate Chapter"
    Browser->>GC: POST /generateChapter
    GC->>Jobs: createJob() → status: queued
    GC->>Tasks: enqueue generateChapterTask
    GC-->>Browser: 202 { jobId, status: "queued" }
    Browser->>Jobs: attach realtime listener

    Tasks->>Worker: dispatch
    Worker->>Jobs: status: processing (10)
    Worker->>Agent: callAgentWithRetry("generateChapter", ...)
    Agent-->>Worker: { content, title, summary }
    Worker->>Jobs: status: processing (70)
    Worker->>Worker: write chapters/{id} doc
    Worker->>Jobs: status: completed (100, result)

    Jobs-->>Browser: realtime update: completed
    Browser->>Writer: renders the new chapter
```

The **202 response** is the key signal: the HTTP function returns almost instantly with just a job ID, and all the real work happens after that response has already gone back to the browser.

## Why Firestore listeners instead of polling

The browser doesn't ask "is it done yet?" on a timer — it attaches a **realtime listener** to `jobs/{jobId}` and Firestore pushes every status change the moment it's written. This is one of the concrete reasons TheTaleTribe is built on Firebase: this exact pattern (fire off async work, watch a document for completion) would otherwise require a polling loop, a WebSocket server, or a separate pub/sub system to build by hand. Firestore gives it for free.

`getJobStatus` also exists as a plain HTTP endpoint for cases where a listener isn't convenient (e.g. a script or a page that just reloaded), but the primary UX path is the listener.

## Cloud Tasks: why not just run the work inline in the Function

`generateChapterTask` runs as a **Cloud Tasks worker**, not inline inside the `generateChapter` HTTP function. This buys two things:

- **Automatic retries on infra failure.** Cloud Tasks retries a failed dispatch up to `maxAttempts: 3` if the worker crashes or times out — no custom retry logic needed.
- **Deterministic app failures don't retry pointlessly.** If the agent itself returns a real error (bad input, LLM refusal), the worker catches it, writes `status: failed` with the error message onto the job, and returns normally — telling Cloud Tasks "this attempt succeeded" so it doesn't blindly retry a failure that will never succeed.

## Where else this pattern shows up

Chapter generation is currently the only thing that uses the full `jobs/{id}` machinery, but nothing about it is chapter-specific — the job document carries a `type` field precisely so anything else slow enough to need a spinner longer than a couple of seconds can reuse it. Indexing (embedding new content for retrieval, [doc 5](RAG-and-Vector-Memory)) uses a related but simpler mechanism — a debounced Cloud Task with no visible job document, since the user isn't waiting on it.
