# 14. Competitions: Lifecycle, Voting & Settlement

An admin funds a prize pool in **TALE** (the platform's ledger token — see [doc 12](Token-Economics-and-Reservations)), writers join and submit a published story, a blind vote decides a winner, and the pool pays out automatically once voting closes. This doc walks the full path from creation to payout — the data model, the phase machine, and the design choices that keep it fair (a hidden tally) and safe (escrow, idempotent settlement, a reproducible results digest).

If you only read one section, read [Voting — a hidden, replaceable ballot](#voting--a-hidden-replaceable-ballot) and [Settlement](#settlement--ranking-payout-and-a-reproducible-receipt).

## The five-phase lifecycle

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> open: escrow funded &<br/>startDate reached
    open --> voting: deadline reached
    voting --> settling: settlement claimed
    settling --> settled: payout confirmed
    draft --> cancelled
    open --> cancelled
    voting --> cancelled
    cancelled --> [*]
    settled --> [*]
```

- **draft** — escrow funding still in flight, or `startDate` hasn't arrived yet. A draft whose escrow isn't `funded` is deliberately never advanced to `open`, even past its start date.
- **open** — entries accepted.
- **voting** — ballots accepted; the running tally is unreadable by any client.
- **settling** — transient. Settlement has claimed the competition, voting is frozen, payout may be in flight.
- **settled** / **cancelled** — terminal.

The frontend also derives a purely cosmetic `CompetitionStatus` (`upcoming` / `active` / `completed`) from `phase` for card badges. It's never stored and never authoritative — `phase` is the only source of truth.

### Three mechanisms drive a phase forward, deliberately redundant

1. **Lazy advance** (`ensurePhase`, called via `loadCompetitionWithPhase` at the top of every join/submit/vote/settle request) — the correctness backbone. Every real request transactionally brings the stored `phase` up to date against the wall clock before acting, so even if nothing else below ever ran, the next user action self-heals it.
2. **A scheduled Cloud Task** (`competitionAdvanceTask`), enqueued for the doc's `nextTransitionAt` whenever `ensurePhase` changes phase — advisory/liveness, so a competition page doesn't show a stale phase just because no one happened to hit an endpoint at the exact right moment. It re-reads the doc on dispatch and no-ops if the underlying date changed or the doc is gone.
3. **A manual admin override** (`advanceCompetitionPhase`) — for unsticking something by hand. It explicitly refuses to target `settling` or `settled` (409, "Use settleCompetition to settle a competition"), since that transition requires the ranking + payout transaction below, not just a clock check.

`voting → settled` is never a plain field write anywhere in the codebase — it only ever happens through the settlement transaction.

## Data model

```
competitions/{id}                              phase, escrowState, prizePool, counters
  ├── participants/{userId}                    { userId, joinedAt }
  ├── submissions/{userId}                     doc id = entrant's uid — one entry per person
  ├── votes/{voterId}                          doc id = voter's uid — the ballot ({submissionIds[]})
  └── private/tally                            { counts: {submissionId: n} } — unreadable by any client

users/{uid}/competitionJoins/{competitionId}   denormalized "which comps am I in" index

tokenAccounts/{accountId}                      user:{uid} or escrow:competition:{id} — balance projection
ledgerTransfers/{idempotencyKey}               double-entry ledger; doc id IS the idempotency key
```

Key `competitions/{id}` fields:

| Field | Notes |
|---|---|
| `phase` | `draft \| open \| voting \| settling \| settled \| cancelled` |
| `escrowState` | `unfunded \| funding \| funded \| released \| refunded` |
| `prizePool` | `{ assetId: "TALE", symbol, decimals, amount }` — amount in integer minor units |
| `escrowAccountId` | `escrow:competition:{id}` — the pseudo-account holding the pool |
| `participantsCount` / `submissionCount` / `ballotCount` | server-maintained counters |
| `nextTransitionAt` | when the next clock-driven transition is due; drives the scheduled task |
| `results` | `[{ rank, userId, submissionId, votes, amount }]` — written once, at settlement |
| `resultsDigest` / `resultsDigestPayload` | SHA-256 of a canonical, fixed-key-order JSON payload — reproducible by anyone given the payload |

The access-control fact that matters most: **`competitions/**` writes are entirely denied to clients** in `firestore.rules`. Every mutation goes through an `onRequest` Cloud Function running the Admin SDK. The rules file carries a comment noting an earlier version relied on a disabled *button* to gate admin actions client-side — a real vulnerability — which is why every write is now checked server-side instead.

## Creating and funding a competition

```mermaid
sequenceDiagram
    participant Admin
    participant Fn as createCompetition
    participant DB as Firestore
    participant Escrow as LedgerEscrow

    Admin->>Fn: POST /createCompetition {title, dates, prizeAmount, ...}
    Fn->>Fn: requireAdmin + validateCompetitionCreate
    Fn->>DB: create doc — phase: draft, escrowState: funding
    Fn->>Escrow: fund({competitionId, funderUserId: admin, amount})
    alt insufficient balance
        Escrow-->>Fn: state: failed
        Fn->>DB: delete the draft doc
        Fn-->>Admin: 402
    else funded
        Escrow-->>Fn: state: confirmed
        Fn->>DB: escrowState: funded, phase: open if startDate has passed else draft
        Fn-->>Admin: 200 {competition}
    end
```

`requireAdmin` checks a Firebase Auth custom claim, verified server-side — this endpoint has no creator-or-admin fallback like update/cancel do. Validation (`competitionValidation.ts`) is the authority; client-side checks in `Competitions.tsx` are UX only:

| Rule | Value |
|---|---|
| `title` / `description` / `category` | ≤200 / ≤5000 / ≤64 chars, required |
| `tags` | deduped, ≤10, each ≤32 chars |
| `maxParticipants` | optional whole number, 1–10,000 |
| `deadline` | must be after `startDate` |
| `votingDeadline` | at least 1 hour after `deadline` |
| `prizeAmount` | valid positive minor-units amount — zero-prize competitions are rejected |

The escrow itself is a real double-entry ledger, not just a number on the doc: `LedgerEscrow.fund/release/refund` each call `transfer()` in `ledger.ts` with balanced postings between the `user:{uid}` and `escrow:competition:{id}` pseudo-accounts, written to `ledgerTransfers` keyed by an idempotency key like `escrow:fund:competition:{id}`. If the process crashes between the doc write and the funding call, the doc is left visibly `escrowState: funding` rather than silently wrong.

**The prize is immutable once created** — `updateCompetition` throws 422 if `prizeAmount` is present in the patch. Editing is otherwise allowed while `phase` is `draft`/`open`. **Cancelling** (creator or admin) refunds the full pool back to the creator via `escrow.refund`, is idempotent (calling it twice on an already-cancelled competition just returns 200), and there is no delete endpoint — a competition that ever held escrow can't be removed, only cancelled.

## Joining and entering

"Joining" and "submitting a story" are two separate, ordered steps enforced server-side, not just by UI sequencing.

```mermaid
sequenceDiagram
    participant User
    participant Join as joinCompetition
    participant Submit as submitToCompetition
    participant DB as Firestore

    User->>Join: POST /joinCompetition
    Join->>DB: transaction — reject if already joined / closed / full
    Join->>DB: create participants/{uid}, users/{uid}/competitionJoins/{id}
    Join->>DB: increment participantsCount

    User->>Submit: POST /submitToCompetition {storyId}
    Submit->>Submit: phase must be "open"; reject the competition's own creator
    Submit->>DB: verify story.userId == caller && story.isPublished
    Submit->>DB: transaction — requires participants/{uid} to already exist
    Submit->>DB: set submissions/{uid} {status: "submitted", ...}, increment submissionCount
```

There's no token cost to join or enter — only competition *creation* moves TALE. The frontend's `CompetitionDetail.tsx` auto-joins before submitting if the user hasn't already joined ("entering implies joining"). Withdrawing a submission is only allowed while `phase === "open"` — once voting starts, other entrants have already read and possibly voted on it, so it can't be pulled.

## Voting — a hidden, replaceable ballot

A vote isn't a single click-to-increment action — it's a **ballot**: the caller submits the complete set of `submissionIds` they back on every call, and it fully replaces their previous choice. The ballot lives at `votes/{voterId}` (doc id = the voter's own uid), so the schema itself guarantees one ballot per person.

```mermaid
sequenceDiagram
    participant User
    participant Fn as castCompetitionVote
    participant DB as Firestore

    User->>Fn: POST /castCompetitionVote {submissionIds}
    Fn->>Fn: phase must be "voting"
    Fn->>Fn: dedupe; reject if count > maxVotesPerUser (default 3)
    Fn->>Fn: reject if submissionIds includes caller's own uid
    Fn->>DB: read users/{uid}.storyCount — require >= 1
    Fn->>DB: transaction: read prior ballot + private/tally + chosen submissions
    Fn->>DB: reject any chosen id whose submission.status != "submitted"
    Fn->>DB: recompute private/tally.counts (diff old vs new ballot)
    Fn->>DB: write votes/{uid}, increment ballotCount only on a voter's first ballot
    Fn-->>User: 200
```

Two checks are worth calling out:

- **Self-voting is structurally cheap to block.** Because a submission's document id *is* the entrant's uid, the check is just `submissionIds.includes(userId)`.
- **Eligibility is gated on having published something.** `users/{uid}.storyCount >= 1` is required to vote at all (403 "Publish a story before voting") — the only anti-sockpuppet check beyond auth; there's no separate rate limiting or IP check on voting.

The tally itself lives only at `competitions/{id}/private/tally`, and `firestore.rules` denies **every** client read and write on that path. This is what makes "results are hidden until settlement" a database-enforced guarantee rather than a UI convention that a curious user could bypass by reading Firestore directly. A voter can `get` (never `list`) their own `votes/{their-uid}` doc, which is how the UI shows "you've backed 2 of 3" without ever exposing standings.

## Settlement — ranking, payout, and a reproducible receipt

Settlement is triggered by an admin (`settleCompetition`, `requireAdmin`) or by the scheduled task firing at `votingDeadline`. Both paths call the same core function.

```mermaid
sequenceDiagram
    participant Trigger as Admin or scheduled task
    participant S as settleCompetition
    participant DB as Firestore
    participant Escrow as LedgerEscrow

    Trigger->>S: settleCompetition(competitionId)
    S->>DB: transaction — CAS phase voting -> settling
    Note over S,DB: idempotent: already-settled returns stored results, not an error
    S->>DB: read submissions (status=submitted) + private/tally.counts
    S->>S: rank: votes desc, then earliest submittedAt, then submissionId
    S->>S: winner-take-all — rank 1 gets the full pool, everyone else gets 0
    alt zero entries, or top vote count is 0
        S->>Escrow: refund({competitionId, funderUserId: creator})
    else a real winner
        S->>Escrow: release({competitionId, payouts: [winner], resultsDigest})
    end
    S->>DB: transaction — write phase: settled, escrowState, results, resultsDigest
    S->>DB: best-effort: denormalize voteCount/finalRank onto each submission
```

Notable design choices:

- **Winner-take-all, not proportional.** `computePayouts` gives the entire pool to rank 1 and `"0"` to everyone else. Zero votes cast at all (nobody voted, even if people entered) is treated as "no community signal" and refunds the creator rather than awarding a prize on submission order alone.
- **Deterministic tie-breaking.** Ties on vote count fall back to earliest `submittedAtMs`, then a lexicographic `submissionId` compare — a total order, not relying on sort stability — so the result is reproducible by anyone re-running the same inputs.
- **A reproducible digest, not just a stored result.** `resultsDigest` is a SHA-256 hash of a canonical, fixed-key-order JSON payload (`resultsDigestPayload`) that's stored alongside it — so the competition's outcome can be independently verified rather than trusted on the app's word.
- **Vote counts become visible exactly once, and only after money has moved.** `denormalizeVoteCounts` runs last, best-effort, after the payout is confirmed — `SubmissionCard.tsx` only ever renders `voteCount` when it's defined, which is never true before settlement.
- **The escrowed amount is sanity-checked before any payout.** `settleCompetition` asserts `escrow.escrowedAmount(competitionId) === prizePool.amount` and, after paying out, that the total payout drains the pool to exactly zero — it refuses to pay from a balance it can't account for.

## Permissions summary

| Action | Who | Enforced by |
|---|---|---|
| Create competition | `admin` claim only | `requireAdmin` on `createCompetition` |
| Update / cancel competition | creator or admin | `assertCanManage` |
| Manually override phase | `admin` claim only | `requireAdmin` on `advanceCompetitionPhase` |
| Settle a competition | `admin` claim only | `requireAdmin` on `settleCompetitionEndpoint` |
| Join / submit / withdraw / vote | any authenticated user | `requireAuth` + business-rule checks (phase, ownership, publish state, `storyCount`) |
| Read competitions / submissions | public | `firestore.rules: allow read: if true` |
| Read own ballot | the voter, own doc only | `allow get: if auth.uid == voterId; list: false` |
| Read live tally / ledger transfers | nobody | `allow read, write: if false` |

## Where this sits relative to AI credits

TALE and the `tokenAccounts` / `ledgerTransfers` collections here are a **separate ledger from creditProxy's AI-usage credits** described in [doc 7](Credit-Reservation-Flow) and [doc 12](Token-Economics-and-Reservations) — different currency, different purpose (funding prize pools vs. metering LLM calls), and no shared code path. What they do share is the underlying philosophy: real double-entry postings with idempotency keys, rather than mutating a balance field in place, so a crash mid-operation leaves a visibly incomplete state instead of a silently wrong one.
