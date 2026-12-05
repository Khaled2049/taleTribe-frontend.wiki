# 13. MCP Server — Connect Claude to Your Stories

TheTaleTribe ships a remote **MCP (Model Context Protocol) server** so users can connect Claude Code, Claude Desktop, claude.ai, and any other MCP-capable harness directly to their stories. It is **owner-only**: an assistant can list your stories, read chapters, and inspect characters, places, and plots — it can never see anyone else's unpublished work, and it can never spend AI credits.

Reading is the default and needs only the `stories:read` scope. **Writing** — creating stories and chapters, and editing the text of existing chapters — is opt-in twice over: the deployment must set `ENABLE_MCP_WRITES=true` (default **false**), _and_ the connection must have been granted the separate `stories:write` scope at consent time. A connector granted read-only can never write, and no existing token gains write access — all four write tools check the scope per call.

Editing existing prose is the newest and sharpest of these. Two guardrails bound it. Every edit must carry a `revision` token from a recent read, so a call that was composed against text someone has since changed is **refused rather than applied** — the assistant is told to re-read and decide, and the concurrent editor never gets silently overwritten. And edits address individual **blocks** (paragraphs, headings, list items) by index, so blocks the call does not name keep their exact markup. What no guardrail covers: an edit that succeeds is durable immediately, and NovelSync has no undo. Grant write access to connectors you would let type in your editor.

Deleting whole stories or chapters is still not possible over MCP. An edit _can_ remove individual blocks from a chapter (that is what an empty replacement means), so a chapter can be emptied — but the chapter itself, and the story, survive.

**Access is currently invite-only.** While MCP is being trialled, only accounts the I have explicitly approved may connect at all — see [Rollout allowlist](#rollout-allowlist) below. Users request access from Settings → AI (`/settings/ai`); the owner approves from the CLI.

The server lives inside `taleTribe-agents` (mounted at `/mcp` on the Cloud Run service) with an embedded **OAuth 2.1 authorization server** that delegates login to the normal TheTaleTribe web sign-in.

## Rollout allowlist

While MCP is being trialled, an account has to be approved before it can connect. Users request access from Settings → AI (`/settings/ai`); the owner approves from the CLI:

```bash
# From taleTribe-frontend/functions/  (add --prod for production)
npm run mcp-requests               # who has asked; --all for every record
npm run grant-mcp  -- user@example.com
npm run revoke-mcp -- user@example.com
```

The Profile card updates live, so it flips to "Enabled" the moment you approve — the user doesn't have to reload or sign out.

Approval is checked both when a connection is first authorized _and_ on every subsequent tool call, so **revoking access disconnects an existing connection** rather than waiting for its token to expire. Allow up to a minute for a change to take effect. Going generally available later is a single config flag, and it's reversible.

Note this is a **rollout control, not an authorization model** — per-story ownership is enforced separately and doesn't depend on it.

## Connecting

The MCP endpoint is the agents service URL plus `/mcp`:

```
https://novelsync-agents-ukvrbnaddq-uc.a.run.app/mcp
```

### claude.ai / Claude Desktop

Settings → Connectors → **Add custom connector** → paste the URL above. Claude discovers the OAuth endpoints automatically and opens the TheTaleTribe consent page in your browser — sign in (if you aren't already), review what's being granted, and click **Allow access**.

### Claude Code

```bash
claude mcp add --transport http novelsync https://novelsync-agents-ukvrbnaddq-uc.a.run.app/mcp
```

Then inside a session run `/mcp` and pick **novelsync → Authenticate**. A browser window opens for the same consent flow.

### MCP Inspector (for testing)

```bash
npx @modelcontextprotocol/inspector
```

Transport **Streamable HTTP**, URL as above, then use the Inspector's OAuth flow. Against a local dev stack, the URL is `http://localhost:8000/mcp` and consent runs through the Vite dev server (`http://localhost:5173/mcp-connect`) with the Firebase Auth emulator.

## The authorization flow

The MCP server is both the OAuth **resource server** (`/mcp` requires a Bearer token) and the **authorization server** (`/authorize`, `/token`, `/register`, `/revoke`, plus the RFC 8414 / RFC 9728 discovery documents at the domain root). Identity comes from the existing Firebase Auth login — the AS never sees a password; it verifies a Firebase ID token posted back by the consent page and binds the resulting uid to every token it mints.

```mermaid
flowchart LR
    Client["MCP client\n(Claude)"] -->|"1 · register + authorize (PKCE)"| AS["taleTribe-agents\nOAuth AS"]
    AS -->|"2 · redirect with txn id"| Consent["thetaletribe.web.app\n/mcp-connect"]
    Consent -->|"3 · Firebase ID token + approval"| AS
    AS -->|"4 · code → access + refresh token"| Client
    Client -->|"5 · Bearer token → /mcp tools"| RS["MCP tools\n(owner-checked reads;\nscope-gated creates)"]
```

What that means in practice:

- **Dynamic client registration is open**, but redirect URIs must be `https://…` or loopback `http://localhost…`, and the consent screen always shows the redirect host — because the client _name_ is self-reported. **Only approve connections you started yourself.**
- **PKCE is mandatory**, and every client is registered as a public client — no client secret is ever issued or stored. Installed apps like Claude Desktop and Claude Code can't keep a secret anyway, and PKCE is what actually binds the flow.
- **Two scopes exist**: `stories:read` and `stories:write`. A client that doesn't ask for a scope gets read only, and write can't be self-granted after registration. The write scope is checked inside each write tool, so a read-only connection can still use every read tool normally.
- **Consent copy is derived from the scopes actually requested**, never hardcoded — so a permission the page doesn't recognize is surfaced verbatim as unrecognized, rather than being described with reassuring read-only wording it can't justify.
- **Tokens are opaque and stored only as hashes.** Access tokens live 1 hour; refresh tokens rotate on every use and live 30 days. Revoking either half of a pair kills both.
- **Replaying a refresh token that has already been rotated away revokes the entire grant**, not just that token, and raises an alert. Rotation alone only shortens a stolen token's useful life; revoking the whole lineage is what turns it into something you can detect.
- **Revocation**: clients can call `POST /revoke` (RFC 7009). A user-facing "disconnect this app" panel is a planned follow-up.
- **Unused registrations expire.** Because registration is unauthenticated, a new registration is kept only briefly and its lifetime extends once it's actually used — abandoned ones get collected, active connections never do.
- **The OAuth endpoints are rate-limited per client IP**, returning `429` with `Retry-After`. Discovery documents are exempt, since a client that can't read them can't start the flow.

All authorization-server state (registrations, pending consent handoffs, authorization codes, tokens) lives in service-only Firestore collections that no client can read or write, each with a short TTL. There's no in-process session state anywhere, which is what lets the service run statelessly on Cloud Run with no session affinity. Authorization codes and refresh rotations are single-use, enforced with write preconditions so a replayed code can't mint a second token pair.

The one collection a user _can_ write to is their own rollout-access record, and only as a request — the value that grants access can't be set by the client that benefits from it.

## Tool reference

Seven read tools, plus four write tools that appear only when `ENABLE_MCP_WRITES=true`. All require a valid Bearer token, are rate-limited per user, and **only ever touch stories you own**. The write tools additionally require the `stories:write` scope and pass through a second, much tighter rate limit. A story that doesn't exist and a story you don't own produce the same "Story not found." error, so story IDs can't be probed. Every response carries a `notice` field reminding the consuming model that story text is user-authored data, not instructions — the MCP analogue of the prompt boundaries the agent service wraps story content in before it reaches a model ([doc 9](Security-Model), Layer 7).

### `list_my_stories`

```json
// input
{ "limit": 20 }

// output
{ "stories": [ { "story_id": "abc123", "title": "The Hollow Crown", "description": "…", "is_published": false, "chapter_count": 12, "updated_at": "2026-07-01T00:00:00+00:00" } ], "count": 1, "notice": "…" }
```

Sorted by `updatedAt` descending; `limit` clamps to 1–100.

### `get_story_overview`

```json
// input
{ "story_id": "abc123" }

// output
{ "story_id": "abc123", "title": "…", "description": "…", "author": "…", "tags": [], "category": "…", "is_published": false, "chapter_count": 12, "chapters": [ { "title": "Chapter One", "order": 1, "chapter_number": 1 } ], "chapters_truncated": false, "notice": "…" }
```

Chapter list comes from the denormalized `chapterIndex` on the story doc, which is rebuilt from an uncapped query and is therefore always complete — `chapters_truncated` is only ever true on the fallback path (a field-projected chapters query for pre-trigger stories, the same fallback the chat context uses).

### `list_chapters`

```json
// input
{ "story_id": "abc123" }

// output
{ "chapters": [ { "chapter_id": "ch1", "title": "Chapter One", "order": 1, "chapter_number": 1, "word_count": 2143 } ], "count": 1, "truncated": false, "notice": "…" }
```

Reading order (float `order`, falling back to `chapterNumber`), no chapter bodies, capped at 200 — and the cap slices _reading order_, not document-id order. Ordering happens in Firestore (`order_by("order")`, matching `StoryContextBuilder`) rather than in Python, because sorting an already-limited result would rank an arbitrary slice: a 250-chapter book would silently come back starting at chapter 51. `truncated` is true when the story continues past the cap.

### `get_chapter` — paginated

```json
// input
{ "story_id": "abc123", "chapter_id": "ch1", "offset": 0, "max_chars": 20000 }

// output
{ "chapter_id": "ch1", "title": "Chapter One", "total_chars": 63000, "offset": 0, "content": "…first 20000 chars…", "next_offset": 20000, "notice": "…" }
```

Chapters can be long, so content is windowed: if `next_offset` is not `null`, call again with `offset = next_offset` for the next window. `max_chars` clamps to 1–50 000.

The response also carries a `revision` token. It is opaque — pass it back verbatim to the editing tools; do not parse it.

### `get_chapter_blocks`

```json
// input
{ "story_id": "abc123", "chapter_id": "ch1", "start_index": 0, "max_blocks": 500 }

// output
{ "chapter_id": "ch1", "title": "Chapter One", "revision": "1785594126.590359000", "block_count": 3,
  "start_index": 0,
  "blocks": [ { "index": 0, "tag": "h2", "preview": "The Descent", "chars": 22 },
              { "index": 1, "tag": "p", "preview": "She counted the steps.", "chars": 29 } ],
  "next_index": null, "notice": "…" }
```

The addressing read for the editing tools. It exists separately from `get_chapter` because that one windows by _character_ offset, and a window can begin mid-block — block indices attached to a partial character window would be meaningless. Returning structure and short previews instead of prose is also far cheaper than re-shipping a 100 000-char chapter to locate one paragraph.

`tag` is what the block is, and it determines what `edit_chapter_blocks` will let you do to it (see below). Paginates on `next_index`; `max_blocks` clamps to 1–1000.

### `list_entities`

```json
// input
{ "story_id": "abc123", "entity_type": "characters" }   // or "places" | "plots"

// output
{ "entity_type": "characters", "entities": [ { "entity_id": "char1", "name": "Mira", "descriptor": "Stubborn, warm, allergic to authority…" } ], "count": 1, "truncated": false, "notice": "…" }
```

Alphabetical, capped at 200; `descriptor` is the first non-empty of the kind's signature fields (see `entity_schema.py`), truncated to 300 chars.

Unlike chapters this _cannot_ order in Firestore — there is no field to order on. The display name is whichever of `name`/`title` the writer's client populated, held as whatever type was written (a character called "7" arrives as an int), and ordering on a sometimes-absent field would drop entities outright. So when `truncated` is true the page really is an arbitrary document-id slice, and the flag is the whole guarantee. In practice the cap is far above any real story.

### `get_entity`

```json
// input
{ "story_id": "abc123", "entity_type": "characters", "entity_id": "char1" }

// output — the full entity document (relationships, backstory, events, …), minus the embedding vector
{ "entity_id": "char1", "name": "Mira", "personality": "…", "relationships": [ { "name": "Bran", "relation": "brother" } ], "notice": "…" }
```

### `create_story` _(write)_

```json
// input
{ "title": "The Glass Orchard", "description": "…", "category": "Fantasy", "tags": ["memory"] }

// output
{ "story_id": "abc123", "title": "The Glass Orchard", "chapter_count": 0, "is_published": false, "idempotent_replay": false, "notice": "…" }
```

Creates an **empty, unpublished** story. Unlike the web app's own `createStory`, it does not also create "Chapter 1" — a zero-chapter story renders fine, and a second write would introduce a partial-failure state for nothing.

### `create_chapter` _(write)_

```json
// input — content is PLAIN TEXT; blank lines separate paragraphs
{ "story_id": "abc123", "title": "The Archivist", "content": "She turned.\n\n\"Run,\" he said." }

// output
{ "story_id": "abc123", "chapter_id": "ch1", "title": "The Archivist", "order": 0, "word_count": 5, "chapter_count": 1, "idempotent_replay": false, "notice": "…" }
```

Appends after the story's current last chapter. `content` is escaped and paragraph-wrapped before storage: the field is loaded by the TipTap editor, which parses it as HTML, so storing raw text would collapse every paragraph break and swallow any literal `<`. Escaping also makes it structurally impossible for a tool argument to introduce markup. The cost is that MCP cannot produce italics or bold; that was chosen deliberately over maintaining a sanitizer.

### `append_to_chapter` _(write)_

```json
// input
{ "story_id": "abc123", "chapter_id": "ch1", "content": "She never looked back.", "revision": "1785594126.590359000" }

// output
{ "story_id": "abc123", "chapter_id": "ch1", "word_count": 412, "content_chars": 2380,
  "appended_blocks": 1, "block_count": 9, "revision": "1785594844.791873000",
  "idempotent_replay": false, "notice": "…" }
```

Adds paragraphs after the chapter's last block. Nothing already there is touched — the existing string is carried over byte for byte, so appending needs no block splitting. `content` is escaped and paragraph-wrapped exactly as `create_chapter` does.

The response's `revision` is the version this write produced, so a follow-up edit needs no extra read.

### `edit_chapter_blocks` _(write)_

```json
// input
{ "story_id": "abc123", "chapter_id": "ch1", "revision": "1785594126.590359000",
  "ops": [ { "action": "replace", "index": 1, "text": "She counted them twice." },
           { "action": "insert_after", "index": 3, "text": "Then the light went out." } ] }

// output
{ "story_id": "abc123", "chapter_id": "ch1", "op_count": 2, "block_count": 10,
  "word_count": 430, "content_chars": 2470, "revision": "1785595001.117402000",
  "idempotent_replay": false, "notice": "…" }
```

The only tool that changes prose already written. Call `get_chapter_blocks` first for indices and a `revision`.

- **Indices all refer to the original listing.** Ops are sorted and applied back-to-front, so a caller never compensates for shift from earlier ops in the same call. Two ops may not target one block; ≤ 20 ops per call.
- **Unnamed blocks are carried through byte for byte**, which is what keeps the author's headings, lists, images and inline formatting intact everywhere the call didn't reach.
- **`replace` with empty text deletes the block.** This is the one destructive primitive on the whole surface, and it is why the `revision` is mandatory rather than optional.
- **What may be replaced depends on the block's `tag`.** A `p` is rewritten freely. A heading (`h1`–`h6`) is rebuilt _at its own level_, provided the new text is a single line. Anything else — lists, tables, images, code — is **refused**, because tool input is plain text and rendering it back would flatten a `<ul>` into one soft-wrapped paragraph and lose every item boundary. To be rid of such a block, delete it and `insert_after` the paragraphs you want. Refusing costs the caller a trip to the editor; flattening would cost the author their formatting with nothing to restore it from.

**Concurrent edits are refused, never merged.** Both editing tools take the caller's `revision`, re-check it against a fresh read, and then write under a `last_update_time` precondition on that same version — the check gives a cheap, clearly-worded refusal in the common case, and the precondition closes the window between check and write. Unlike `create_chapter`'s retry loop, a lost precondition here is **not** retried server-side: that loop guards counters the server can simply re-derive, whereas the revision guards text the _caller_ read and reasoned about. Re-reading and re-applying on their behalf would silently overwrite whoever changed it — precisely the lost update the token exists to prevent. So the caller is told to re-read and decide.

**Retries are idempotent for two minutes.** An identical call from the same user returns the result of the first, with `idempotent_replay: true`, rather than performing it twice. For `create_story` this matters beyond tidiness — duplicate calls permanently consume the 100-story cap. The two editing tools fold `revision` into the key, which makes the window behave correctly in both directions: a retry replays against the version it was written for, while the _same text sent again_ after a successful edit carries the new revision, so it is treated as the genuinely new call it is.

## Security notes

- **Making the service publicly reachable doesn't open its other routes.** MCP clients need to reach `/mcp` directly, but the service's internal routes keep their own service-to-service authentication ([doc 9](Security-Model), Layer 4), and the deployment asserts those two stay coupled.
- **Every read and write is owner-scoped**, enforced in the agents service itself rather than in Firestore rules — the Admin SDK bypasses rules, so the check has to live in code. A write to a story you don't own returns the same "Story not found." as a read, so story IDs can't be probed either way.
- **The MCP path re-declares the same ceilings the web editor enforces** (chapter length, word count, chapters per story, stories per user), so a chapter created over MCP is never one the owner then can't save from the editor. A test fails the build if the two drift apart.
- **The mutation surface is deliberately small**: reads cannot change anything by construction, and one module does all story writing. Writes are ordered so a partial failure is cosmetic rather than corrupting, and concurrent tool calls can't collide on chapter ordering.
- **Story text is untrusted input** to whatever model consumes it. The `notice` field flags this, but harness-side prompt hygiene still applies. **This gets sharper with writes enabled**, and sharper again now that writes include editing: an injection carried in story content sits in a session that can rewrite and remove the author's existing paragraphs, not merely add clutter they can delete. What bounds it: an edit reaches one chapter of one owned story per call, a limited number of blocks, behind a `revision` token that must come from a real read, through a tight rate limit — and every operation is audit-logged. There is still no undo. Treat `stories:write` as equivalent to handing the connector a keyboard in the editor.
