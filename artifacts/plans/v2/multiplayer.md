# Multiplayer · What do we share?

[Proposal](./README.md) · [Interactive example](./index.html#multiplayer) · [Projections](./projections.md) · [Runtime](./runtime.md)

Two people can plan a trip together without inviting each other into their private conversations. What they need to share is the itinerary. An **activity** gives them a place to collaborate, a **session** gives each conversation a place to run, and a **projection** gives each participant a view of the work.

The proposal is to support the first two cases below directly. Use the third to test the boundaries of the design. Leave membership, sharing policy and the choice of storage to the host.

## Three kinds of multiplayer

### 1 · A person and an agent

In the print studio the designer changes the quantity in an editor. The assistant can request the same change through a tool. Both paths reach the same typed command on P7. The host knows who made the request and which revision they saw. The designer alone can approve a proof. If the assistant suggested eighty copies, the suggestion stays distinct from the designer's approval.

Projector already has [actor identity and audience on messages](https://github.com/endograph/projector/blob/314a032/packages/projector/src/types.ts#L122). Keep that distinction. A frame should identify its source even when no dialogue was produced. Preserve individual message attribution within a batch. The host verifies identity and permissions independently of labels in the model's input.

### 2 · Independent agents

A voice session talks with the designer, a desktop session compares paper stocks and a background session monitors a print job. They can use different models, run on different machines and advance their own cursors. None has to be the permanent supervisor.

| Need | Mechanism | Example |
| --- | --- | --- |
| Awareness | Read permitted frames when they arrive. | A comparison is available. The call can use it on its next decision. |
| Coordination | Validate a command against the current activity. | Reject a price based on the old quantity even if the call missed the edit. |
| A response from a particular worker | Address a request explicitly and correlate the result. | The call asks the research session to compare two paper stocks. Only the addressed session takes the job. |

An observation does not assign work. If the comparison arrives after the call ends, its evidence may still be useful. The result cannot reopen a settled response. Try ordinary requests and results in frames before introducing a separate delegation protocol.

### 3 · People and their own agents

Alice has a private budget of $2,000. Bob is arranging a surprise. They choose to share trip T7. In this example each person allows their own assistant to use their private notes and propose departures. Only people can accept an option for themselves.

| View | Alice | Alice's assistant | Bob | Bob's assistant |
| --- | --- | --- | --- | --- |
| Itinerary and shared proposals | Read | Read | Read | Read |
| Private budget | Read | Read | — | — |
| Surprise plans | — | — | Read | Read |
| Propose a departure | Yes | Yes | Yes | Yes |
| Accept as a traveler | Alice only | — | Bob only | — |

Suppose Alice's assistant recommends the 09:20 train. Alice asks it to share the option. The host checks access and the current trip revision, then commits the proposal and a shared frame together. The shared fact can be as small as “Alice's assistant proposed the 09:20 train.” The private discussion, the budget and the reason for the choice stay in Alice's history. Bob can accept for himself. That action neither commits Alice nor buys a ticket.

A shared activity needs an explicit audience for **writes** as well as reads. A private model can leak information by copying its reasoning into a shared field. Prefer narrow commands such as `proposeDeparture(optionId)` backed by a public timetable. Require review before posting free text from a private context. Treat derived summaries, search indexes, diagnostics and causal references as possible disclosure paths too. Even a structured choice can reveal a preference. Let the person decide whether to share it.

## Whose log is it?

| Host design | Advantage | Cost |
| --- | --- | --- |
| One history per person | Simple private defaults | A shared fact may need delivery, deduplication and revocation across several histories. |
| One history per scope | One authoritative home for each personal or shared fact | A session can read several streams and needs a cursor for each. |
| One global history with per-frame access | Flexible audiences | Every read, cache and derived view must preserve those permissions. |

**Try one history per scope.** A scope is a host-defined boundary such as a private account or shared project. Alice's assistant reads Alice's permitted history and T7. Bob's assistant reads Bob's permitted history and T7. Each shared edit commits once in the trip scope. Readers can lag independently. There is no need for a total order across scopes or a copy of every conversation in T7.

A host with a single private history can ignore this distinction. A shared chat can still be a product choice. The framework needn't require a `userId`, a room, a global log or an organization model. In the [frame example](./runtime.md#a-possible-frame), `scopeId` illustrates one host's storage key.

## Where should the boundary sit?

- **Projector** carries actor and source attribution, supports typed commands against a stable activity ID, compiles actor-specific projections and runs independent sessions.
- **The host** authenticates actors, determines whom an assistant may represent, selects permitted inputs and validates the destination, action and revision at commit. It owns membership, access changes and history selection.
- **The application** decides which facts can be shared, what requires personal approval and whether to surface a notification. An assistant's permission to read a fact does not grant permission to publish it.

This keeps execution in sessions, progress in activities, perspectives in projections and longer-term context in memory. The host can combine authorized histories without creating a separate state machine for every perspective.

**A question for implementers.** Can two independent assistants collaborate safely with only typed commands and host-selected inputs? Try revoking one assistant's access between proposal and commit. Inspect the actual payloads, including summaries and errors. If host implementations keep duplicating the same checks, which small part should move into Projector?
