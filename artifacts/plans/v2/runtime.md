# Frames, sessions and durable work

[Proposal](./README.md) · [Interactive log](./index.html#history) · [Projections](./projections.md) · [Experiments](./experiments.md) · [Multiplayer](./multiplayer.md)

This is a candidate contract for two implementations to try. The names describe logical records. They don't prescribe a database, a deployment topology or a transport.

## What has authority?

| Value | Owner | What a new executor can trust |
| --- | --- | --- |
| Conversation and work history | Frame log | What an actor said, what was accepted, what was superseded and what evidence arrived. A claim in a message remains a claim. |
| Structured progress | Current version of an activity | The validated proof, quote, approval and submission state for that specific order. |
| An external effect | External system and verified receipts | A matching receipt proves that a request was accepted at a point in time. A missing receipt leaves an ambiguous result. |
| Interaction | Session and its accepted work | Where a result belongs, whether work is still open and which attempt may publish it. |
| Working memory | Running executor | Interim reasoning, caches, partial tokens, audio and connections can disappear between ordinary turns. |
| Derived context | Optional readers | A summary, recent observation or topic can guide retrieval. It cannot grant access or authorize a change. |

The executor makes decisions while it runs. Commit a decision before anything else depends on it. An activity is the authority for its own state even when another session has a stale view. Preserve the meaning of a change in the frame so a future program can understand it without executing old code.

## A possible frame

```json
{
  "id": "f-83",
  "scopeId": "studio",
  "sessionId": "editor",
  "actorId": "designer",
  "causeIds": ["edit-93"],
  "activity": { "id": "P7", "revision": 5 },
  "messages": [
    { "kind": "quantityChanged", "from": 50, "to": 80 },
    { "kind": "quoteInvalidated", "reason": "quantity changed" }
  ]
}
```

Here the host uses `scopeId` to select a history. A single-scope host can leave it implicit. Attribute the frame to its source and preserve the caller of each command, including any delegated authority. Validate identity and authority server-side. Omit activity references for ordinary dialogue. An addressed request also carries a stable stimulus ID. A result names the work it covers. Keep original event time for display, assign a separate read position at commit, and keep optional latency and executor information in provenance. Provider messages can be normalized on the way in and rendered differently on the way out.

## Multiple writers, independent readers

A call on machine A and a proof editor on machine B share an authorized scope. Both can append without reading the latest personal or project head. Each may see the other's dialogue later. A phone on machine C can be offline throughout.

| Position | Writer | Fact | Consequence |
| --- | --- | --- | --- |
| 41·0 | Call A | Request Q1 asks for a price on 50 copies of P7 at revision 4. | The host records accepted work and starts a lookup. |
| 42·0 | Editor B | Command edit-93 changes P7 to 80 copies at revision 5. | The mutation invalidates any old quote and approval. A disconnected reader can still believe the quantity is 50. |
| 42·1 | Editor B | The designer adds a private production note in the same commit. | Only permitted readers receive this separate frame. |
| 43·0 | Call A | Q1 returns a price based on revision 4. | Revalidate the underlying choice, supersede Q1 and suppress its outdated quote. |
| 44·0 | Call A | Q2 requests a price for the current 80 copies. | Start new work only if the caller's intent still applies. Otherwise ask. |
| 45·0 | Call A | A matching quote is saved at revision 6. | Record Q2's outcome once. Printing remains unapproved. |

Positions are illustrative. Use a storage-native **committed** cursor with a tie-breaker inside a batch, or an equivalent resumable feed. A host might use a commit timestamp and ordinal. An allocation counter or wall clock observed before commit can skip a late transaction. A position orders what a reader can scan. Causes and the revision a decision used describe what the writer actually knew.

- **Append.** Authenticate, check scope, validate the frame and deduplicate its stable ID. Return the original outcome on a matching retry. Reject reuse with a different payload. No shared expected head for ordinary appends.
- **Edit.** Validate the current target and expected revision within the write transaction. Two writers changing P7 at revision 4 cannot both succeed. An unrelated note or change to T2 can still commit. Atomic writes to one activity need no global serialization.
- **Read.** Authorize records and fields before transport. Return a bounded page and an opaque continuation for the last position examined. If a page ends at 42·0, the next scan includes 42·1. A fully filtered page still advances. Avoid leaking hidden stream positions through client-visible counters.
- **Resume.** Apply visible frames idempotently and persist the next cursor with the local view. A replayed page is harmless. Scope the cursor to the reader and policy. On access change or expiry, discard invalid cached data and rebuild from an authorized baseline. An offline device cannot learn a revocation instantly. Limit retention accordingly.

One client might only need a projected activity subscription. Let a real offline reader justify a more involved sync protocol.

## Sessions as decision loops

One session makes one decision at a time. A session can outlive both a process and a transport. Any number of sessions may run on different machines. They can share facts without waiting for their background feeds to agree.

```ts
// Protocol sketch. The host controls transactions and waking the loop.
for await (const event of addressedEvents(session)) {
  const inputs = await host.loadForDecision(session, event)
  const decision = decide(event, project(charter, inputs))
  const accepted = await host.commitIfCurrent(decision)
  for (const job of accepted.jobs) dispatch(job)
}
```

A job runs outside the decision and returns results as addressed events. Keep an interrupted session responsive while a network request is in flight. Background dialogue can refresh context but never wakes an answer. A scheduled reminder can start a new, server-initiated session with no reply route. A continuation of existing work returns to its originating session. Every frame has a session, including silent work.

**Settlement.** Record accepted obligations before dispatch. Preserve their IDs until each has a saved outcome, cancellation, supersession or explicit failure. A combined reply names only the inputs it used. If B finishes before A, advancing a read cursor past B cannot erase A. A host can keep an index of outstanding work or a contiguous settled prefix plus the unresolved tail. No separate queue table is required by the proposal.

**Takeover.** If the worker dies between commit and dispatch, a successor discovers open work and reconciles prior outcomes. An attempt token or equivalent fencing check protects authoritative replies. A late verified provider receipt remains evidence even when its original worker can no longer publish speech. Do not replay an old audio buffer on reconnect.

## A minimal persistence sketch

| Logical record | Candidate fields | Access pattern |
| --- | --- | --- |
| Session | Scope, ID, initiator, route, boundary, open work position | Resolve at intake and reuse the result on retry. Find sessions needing attention. |
| Frame | Scope, ID, session, messages, stimulus, causes, activity reference, committed position | Read by scope or session after a cursor. Deduplicate by ID. |
| Activity | Scope, ID, kind, schema version, revision, status, state | Read the target or list open activities visible to the caller. Commit state and frame together. |
| Optional indexes and views | Claim generation, command receipts, outstanding work, message bubbles, summaries, memory cursors | Add for a concrete host guarantee, fast read or measured bottleneck. |

The first three can live together in a single process. A transactional store can co-commit a row and frame. An event-sourced implementation can atomically append the decision and derive the row, provided command validation observes the latest committed revision. If a host can't guarantee a consistent update, document the weaker behavior or limit it to read-only projections. Streaming tokens and traces stay outside the correctness path.

## A print job crosses the transaction boundary

1. The designer approves the exact artwork, quantity and current quote. Changing those inputs invalidates approval. Bind the approval to the selected values and identify the actor.
2. Recheck identity, revision and approval. Commit a pending submission with request ID S9 and a meaningful frame before contacting the printer. Only the reservation winner may dispatch. An identical command retry returns its recorded result even if the row has since advanced.
3. Submit S9 to the printer outside the transaction. Use provider idempotency if supported. A timeout or crash after dispatch leaves the outcome uncertain. Reconcile by S9 if possible. Otherwise block resubmission and ask for verification.
4. A trusted receipt matching S9 commits the provider reference and outcome with the activity update. Deduplicate repeated callbacks. A canceled conversation cannot undo printing. A saved receipt cannot prove the caller heard it.

Multiple drafts can coexist. An application that accepts costly effects should check for conflicting submissions across equivalent drafts at reservation time. The appropriate key is domain-specific. A troubleshooting activity may only record attempts and outcomes. That is a reason to leave generic operations, locks across an entire account and mandatory single-draft rules outside the initial core.

## Recovery is a design choice

On a fresh execution, load pending work, current activities, relevant receipts, bounded dialogue and permitted context. Keep startup cost independent of total log length where possible. If an activity schema changed, use a compatible reader, explicitly migrate the record or stop safely. A model may suggest how older notes map to a new draft. It cannot restore approval or infer that a pending operation failed.

The minimal design supports inspection of retained evidence. Historical reconstruction needs versioned definitions, historical activity values and recorded external inputs. A fork additionally needs isolated writes and stubbed effects. Start without runtime snapshots. Reconsider them if measured restart cost or fidelity makes the trade worthwhile. Should replay support be a first-class host contract? That is an open question for v2.
