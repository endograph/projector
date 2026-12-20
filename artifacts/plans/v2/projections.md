# One application, several views

[Proposal](./README.md) · [Projection inspector](./index.html#views) · [Voice comparison](./index.html#voice) · [Runtime](./runtime.md) · [Multiplayer](./multiplayer.md)

The most useful part of Projector may be its ability to answer “what can this actor see and do right now?” A change to the execution model should make that answer easier to inspect.

## Compiling a decision

Suppose the studio's poster order P7 now calls for eighty copies. A quote for fifty is still in flight. The designer asks “Can we go ahead?” The browser, a voice model, a backend executor and a local model need different views.

| Consumer | Relevant evidence | Permitted response |
| --- | --- | --- |
| Proof editor | Current artwork, quantity, revision and missing quote | Render the editable order. Offer a fresh quote. Keep approval unavailable until the quote matches. |
| Server text or cascade | Authorized dialogue, active order, policy, quote status and eligible tools | Explain the mismatch and offer to refresh the quote. |
| Full-duplex voice | A compact spoken brief, relevant current facts and when to delegate | Keep listening and delegate the pricing question. Report only verified results. |
| Delegated backend | Attributed request, necessary dialogue, current activity and allowed skills | Validate the request against P7 and return a concise result for the right delegation. |
| Local model | A permitted cached proof, possibly stale, and its freshness | Suggest a clarification or preview a layout. Revalidate any subsequent command online. |
| Guest reviewer | Explicitly shared artwork only | Give feedback. Exclude private notes, prices and order controls before transport. |

**Capability is separate from authority.** A client can declare a versioned proof editor, whether it is currently available and what the user is viewing. A supported editor might be closed. An old client might know only text. A guest might have a new build and no edit permission. Intersect supported contracts, current availability, identity and policy. Unknown capabilities stay unavailable. Never claim a view opened without an appropriate acknowledgment.

A possible boundary, using the current [compiled regions](https://github.com/endograph/projector/blob/314a032/packages/projector/src/types.ts#L1144) as a starting point:

```ts
// Illustrative v2 call site. All I/O and access filtering happen in the host.
const input = await host.authorizedInput({ actor, session, stimulus, profile })
const view = project(studio, {
  layout: profile.layout,
  params: input.facts,
  skills: input.skills,
  activities: input.activities,
  history: input.dialogue,
  background: input.background,
  capabilities: input.availableActions,
  budget: profile.budget,
})
return adapter.render(view)
```

1. **Load permitted inputs.** Resolve the actor and destination. Select relevant activities by reference and intent. Ask when two orders fit. Omit uncertain sources. A phone receives only its approved data, even if its local compiler is compromised.
2. **Compose.** Evaluate computed parts from explicit values. Put stable instructions in the preamble. Render the active exchange and necessary tool pairs in history. Place recent activity revisions, current facts and the request near the decision. No hidden database calls in computed parts.
3. **Fit the actor.** Apply slots, layout, available actions and budget. Trim optional background first. Never silently remove a condition required for a safe action. If necessary, narrow the task or ask a question. A client may need a typed view with no prompt at all.
4. **Inspect.** Explain which rule, source and capability included or excluded each part. Keep the inspector subject to its own permissions. An omission diagnostic must not expose the excluded content.
5. **Act.** A compiled tool list can get stale. Recheck access, target, revision and approval at commit. The client can show an optimistic edit and reconcile a rejected command without fabricating a durable frame.

A useful constraint is that two compilations over the same explicit inputs and definitions yield the same logical projection. That says nothing about deterministic model output. Decide later whether a shared intermediate representation is worth its cost on a small device.

## When the audience changes

A session may read several permitted histories. Compile each outgoing view for its intended recipient. Before publishing into a shared activity, check what the sender may disclose to that audience. A private explanation should never hitch a ride in a shared event, a tool result or a topic summary. See [two people and their agents](./multiplayer.md).

## Continuity without routing by topic

A **session** is an execution and delivery boundary. An app can start one on the first message, end one on hang-up or choose an idle threshold for asynchronous messages. A server can open one for a scheduled check and finish silently. The host saves that choice at intake. A **thread** is an optional inferred topic for navigation. An **activity** holds progress. They need no one-to-one mapping.

In a single call the designer asks about an existing print order and starts diagnosing washed-out colors. One session contributes to two summaries. The next morning a message saying “It was the display profile” can resolve the investigation in a fresh session. A Continue action supplies an optional summary and refreshes linked activities. Archive hides a topic. It has no effect on access, work, retention or deletion. A product can skip topic storage entirely.

### Start with the cheapest useful context

- **At open**, capture the session boundary. Include a bounded excerpt of earlier eligible dialogue, an optional selected summary and relevant activity views. If observations exist, include recent interactions and fill only the available gap through that boundary.
- **During the session**, present its own conversation directly. Quote other eligible conversations arriving after the boundary as attributed background. Keep tools, control events and private data out. Refresh activity state separately. No session waits for another reader to catch up.
- **On a correction**, use the current activity for structured facts. Ask if the conversation is ambiguous. Never let background launch work, route a reply, cancel a job or grant consent.

```xml
<fyi session="editor" source="designer" at="14:07">
  I changed the run to eighty copies.
</fyi>
```

Escape content and preserve its role. A tag helps explain origin to a model. Enforce authority in code even if the model follows a malicious instruction inside that text.

**Optional observational memory.** Compare excerpts alone against a bounded, dated set of observations plus recent interactions. A background reader can summarize permitted frames after a session or size threshold, condense older notes and atomically advance its cursor with the update. Preserve sources, corrections and uncertainty. For example, “usually prefers uncoated paper” can inform a suggestion. It never substitutes for the current proof. Filter before deriving and recheck access before reuse. On reset, deletion or revocation, suppress affected derivatives until rebuilt. Avoid blocking the first answer on a summarizer.

## Two voice paths as a design test

The repository already has [cascade](https://github.com/endograph/projector/tree/314a032/packages/livekit-cascade-executor) and [realtime](https://github.com/endograph/projector/tree/314a032/packages/livekit-realtime-executor) executors. Use them as reference points. The proposed full-duplex experiment uses [GPT-Live-1.1](https://developers.openai.com/api/docs/models/gpt-live-1.1) and [application-managed delegation](https://developers.openai.com/api/docs/guides/live-delegation). This is a proposed integration. Support by the existing realtime package should be tested independently.

| Moment | Cascade | Full duplex |
| --- | --- | --- |
| “How much for fifty?” | Recognize speech, compile the turn and request a quote. Synthesize the generated answer. | The model can continue listening and speaking while it delegates pricing. Associate the delegation with a logical request and current revision. |
| “Mm-hmm.” | Decide whether a brief acknowledgment warrants interruption. | Overlap may be normal conversation. Avoid opening a second backend obligation from a caption fragment. |
| “Actually, eighty.” | Stop the affected attempt and queued speech. Validate the edit and start a current lookup. | Supersede the old task, update the live context and withhold obsolete results. Control playback separately if needed. |
| The old quote returns | Suppress stale text and synthesis. | Never send the old price as a current result to the voice model. |
| The new quote arrives | Save the result and track what played. | Supply verified facts to the relevant delegation. Acknowledging a context update cannot establish playback. |

Backend work, dialogue and delivery advance independently. A spoken correction can make a quote obsolete. It cannot recall a job the printer already accepted. A model's transcript is insufficient evidence of user consent or delivered audio. The product may reserve sensitive wording for a controlled playback path.

Keep media queues, captions, provider connection state and token streams in the adapter. Store meaningful dialogue, stable output identities, accepted obligations and their outcomes. The existing [streaming notes](https://github.com/endograph/projector/blob/314a032/TODO.md) make a useful distinction between a logical output and its streaming attempts.

**Open question.** Can the same projection machinery produce a browser view, a cascade prompt and a set of incremental updates to a live model? A promising first experiment is to compile a common set of authorized facts and actions, then let each adapter choose its own rendering cadence.
