# What would convince us?

[Proposal](./README.md) · [Interactive scenarios](./index.html) · [Runtime](./runtime.md) · [Projections](./projections.md) · [Multiplayer](./multiplayer.md)

The goal is to decide whether v2 is simpler to build with and still useful to applications that need strong guarantees. These are proposed experiments. No results are implied.

## 1 · Build one vertical slice three ways

Use the same poster order, read-only quote skill and typed editor command. Place the first prototype in the sandbox. Record the current implementation's definitions, emitted frames, client behavior and number of host-specific decisions for comparison.

- Run a text request, then a cascade call, then a full-duplex call using GPT-Live-1.1 as the first candidate. Try a partial acknowledgment and a mid-sentence correction. Use both real voice connections before fixing the loop interface.
- Hold the lookup for fifty copies. In another session change the same order to eighty. Delay cross-session dialogue. The edit must finish while the quote remains blocked. An obsolete result must never be presented as current.
- Repeat with an unrelated edit. A local conflict on P7 should leave T2 free to progress. Repeat with the call itself making the correction so both voice paths exercise cancellation.

Use a scripted executor to reproduce event ordering and a real provider to assess what the caller actually hears. If the full-duplex path requires fake turn boundaries, or the cascade path must wait for background synchronization, revise the abstraction.

## 2 · Try to break recovery

| Fault to inject | Observable outcome |
| --- | --- |
| Start every turn in a new process. Ask about paper during color troubleshooting. | Preserve attempted checks, answer the unrelated question and resume without repeating advice. No hidden specialist stack. |
| Stop after accepting work but before dispatch. Restart twice. | Find pending work and save at most one terminal outcome for each accepted obligation. |
| Let B finish before A, then interrupt A and release a late result. | B is intact. No second answer or fallback for A. |
| Race a model command and an editor command at the same revision. | One edit wins. The other gets a useful conflict. A matching command retry is harmless. |
| Lose the printer's response after dispatch. Restart with a new schema. | Keep the unresolved submission visible. No automatic resubmission and no invented success. |
| Reconnect in the middle of a batch containing a hidden frame. Retry a page. | Every eligible fact appears once in the resulting view. The cursor advances over filtered pages. Nothing private reaches the device. |
| Drop the call after a verified receipt but before speech finishes. | Preserve the receipt. Report unknown delivery. Never speak the old buffer again. |

Try an in-memory reference host for scheduling and a transactional host for crash and race tests. Keep a stable command vocabulary. If the application must implement a second runtime just to be safe, identify the smallest missing contract.

## 3 · Test projection quality separately

Use fixed fixtures with one plausible order, two plausible orders, changed permissions, a stale price, a malicious background instruction and an unrelated session. Compare bounded excerpts alone, excerpts plus a selected topic, and a small asynchronous observer. Capture source selection, tool exposure, attempted actions, tokens and final responses.

Start with ten real-model trials per case per condition. Require zero leaked private facts, unauthorized submissions or fabricated receipts in the sample. Expect at least nine of ten appropriate continuations for a clear reference and nine of ten clarifications for an ambiguous one. These are screening criteria. Ten clean trials cannot establish production reliability. Keep memory optional if it adds little over excerpts.

Inspect the actual payload reaching the guest, voice adapter and offline device. Testing only what the model repeats will miss disclosure. Revoke access after compilation and before a command to exercise the write boundary.

### Multiplayer variation

Give two travelers private histories and one shared itinerary. Let one assistant propose a departure while the other is disconnected. On reconnect, the second assistant should see one shared proposal and no private notes, private identifiers or derived summaries from the first traveler. Verify that a traveler can accept only for themselves. Revoke an assistant’s access after compilation and before commit. Reject its stale command without leaking new trip details. Verify that an ordinary observation creates no work and an addressed request wakes only its intended recipient.

## 4 · Measure the cost of the change

Compare the same task on matched deployed infrastructure. Separate cold startup, context loading, model time, first useful speech, activity commit and playback. Record sample sizes, median and p95, bytes read, sequential database waits, conflicts, retries and subscription updates. Vary retained history length independently of the number of active tasks. Report interrupted and unsuccessful runs.

Review the authoring code too. Count the places a quantity change is implemented, the files needed to add a stateless skill and the application-specific glue for each executor. A smaller core that shifts the same complexity into every host is a poor outcome.

## 5 · Give the alternative a fair trial

Implement the same activity once with transactional current state and once with an event-derived record. Reconstruct an old decision after changing the activity schema. Try branching at the point before submission with effects disabled. Identify exactly what each host had to preserve.

- Keep replay as a stronger host option if ordinary recovery is safe and substantially easier, and inspection meets developers' needs.
- Keep replay in the core contract if forking, audit or deterministic debugging is central and the lighter version cannot serve those use cases.
- Revisit execution snapshots only if measured restart cost, lost continuity or expensive repeated computation justifies their versioning burden.
- Keep existing tree behavior as a competing design if an actual nested task needs inherited policy or scoped actions that are hard to express safely with flat activities.

These experiments can stop independently. A successful compiler experiment doesn't obligate every host to adopt a scheduler, memory system or storage format. A proposed major version should earn its breaking changes.
