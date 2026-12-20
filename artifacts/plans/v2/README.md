# Projector v2 · What should survive a restart?

**Open proposal** · [Interactive explainer](./index.html) · [Runtime and storage](./runtime.md) · [Projections and clients](./projections.md) · [Experiments](./experiments.md) · [Multiplayer](./multiplayer.md)

This is a direction for discussion. “v2” names a design exercise. The current [core package](https://github.com/endograph/projector/blob/314a032/packages/projector/package.json) is pre-release. None of the new API sketches below are available exports.

Open [index.html](./index.html) locally to try the scenarios. It needs no server, account or API key.

A designer is on the phone with a print studio. “What would fifty copies cost?” While the assistant checks, the designer changes the quantity to eighty in a browser. The price for fifty comes back. Then the voice worker restarts.

Which facts should the next worker be able to rely on? Which price should the caller hear? Could the studio send anything to press?

My proposed answer is small. The order says eighty. The old quote belongs to fifty. The conversation explains the change. Printing requires explicit approval of the current proof, quantity and price. We should be able to enforce all four even if the new worker runs a different model and has never seen the old program.

## Keep the central idea

Projector treats a human and a model as actors in the same application. The browser might receive an editable proof and a typed command. A voice model might receive a sentence and a way to ask for a quote. A local model might see only the artwork dimensions. Each view comes from the same definitions and permitted facts.

Today the [state-complete design](https://github.com/endograph/projector/blob/314a032/packages/projector/docs/state-complete.md) goes further. The [durable frame log](https://github.com/endograph/projector/blob/314a032/packages/projector/docs/durable-frame-log.md) describes rebuilding the machine through replay. That is attractive for debugging, forks and deterministic workflows. It also asks a future implementation to understand how the old implementation ran.

**What if Projector guaranteed recoverable commitments and inspectable projections, while leaving exact machine reconstruction optional?** A new executor should know what was requested, what changed, which work remains open and which outcomes are uncertain. It can infer a reasonable next conversational step or ask. It cannot infer approval, manufacture a receipt or silently retry an uncertain purchase.

That trades away a real capability. A frame stream plus today's activity rows cannot, in general, recreate yesterday's machine. We should reject this direction if that guarantee is essential to the projects people want to build.

## A smaller authoring model

| Concept | Purpose | In the studio |
| --- | --- | --- |
| Charter | Register definitions and their shared vocabulary. | The available skills, activities, layouts and actions. |
| Skill | Supply stateless instructions, parts and tools. | Explain paper weight or look up opening hours. |
| Activity | Give structured progress an identity, version and rules for change. | Print order P7 or a separate color troubleshooting task T2. |
| Frame | Group ordered messages and facts with their source and causes. | The user asked for a quote and the assistant requested one for fifty. |
| Session | Give a stream of interaction one place to make decisions and direct responses. | A call, an editor interaction or a scheduled wake-up. |
| Projection | Compile what a particular actor can see and do now. | A proof editor, a spoken brief or an on-device suggestion. |

A skill has no private saved fields. An activity can exist with no running agent. They compose without a manager or a tree of stateful nodes. Asking about paper weight during color troubleshooting leaves T2 open. Resolving T2 leaves P7 alone. A task may have a detailed state machine inside it. The runtime doesn't need to transition between specialists to express that.

### A possible API

Illustrative TypeScript. The names are deliberately provisional. Assume schema definitions and renderers come from the application.

```ts
const paperGuide = skill({
  key: "paperGuide",
  parts: [paperInstructions, tool(lookupStock)],
})

const printOrder = activity({
  key: "printOrder",
  schemaVersion: 2,
  state: orderSchema,
  commands: {
    setQuantity: {
      input: positiveCopyCount,
      apply(order, copies) {
        requireEditable(order)
        return {
          state: { ...order, copies, quote: null, approval: null },
          event: { kind: "quantityChanged", from: order.copies, to: copies },
        }
      },
    },
  },
  parts: [renderProof, tool(requestQuote)],
})

const studio = createCharter({
  skills: [paperGuide],
  activities: [printOrder],
  layouts: [editor, spoken, local],
})
```

The browser and the assistant can request the same change. Which callers can invoke it is a separate decision. A host authenticates the caller, checks the target, validates the command and commits the revision and event together. A model tool can ask for a change. Only a permitted human action can approve the proof in this example.

```ts
await host.command({
  sessionId: "editor",
  activityId: "P7",
  expectedRevision: 4,
  commandId: "edit-93",
  name: "setQuantity",
  input: 80,
})
```

A useful test of the abstraction is whether the browser can do this without loading model history, and whether the model can see the result without inventing its own parallel version of the order.

**Try another domain.** A programming assistant has a stateless skill for explaining a compiler diagnostic. An investigation tracks failed hypotheses and reproduction steps across processes. A release activity owns a signed approval and a registry receipt. The investigation needs no payment, reservation or generic operations subsystem. The release needs stronger rules than a chat transcript can supply.

## What moves where?

| Existing surface | Possible v2 direction |
| --- | --- |
| [Charter, parts and layouts](https://github.com/endograph/projector/blob/314a032/packages/projector/src/charter.ts) | Keep composable declarations, schema inference, slots, computed parts and the ability to inspect a projection. |
| [Instance actions](https://github.com/endograph/projector/blob/314a032/packages/projector/src/types.ts#L322) | Split node definitions into skills and activities. Remove tree-dependent `spawn`, `cede` and `transition` from application flow. Address commands by stable activity ID. |
| [Client views and optimistic commands](https://github.com/endograph/projector/blob/314a032/packages/projector/src/client/index.ts) | Derive a typed view of an authorized activity and its available commands. Preserve optimistic updates with explicit reconciliation. |
| [Machine and activation scheduling](https://github.com/endograph/projector/blob/314a032/packages/projector/src/machine.ts) | Try one serial decision loop per session. Run slow jobs concurrently. Record accepted work and its outcomes in frames. |
| [Frame messages, metadata and provenance](https://github.com/endograph/projector/blob/314a032/packages/projector/src/types.ts#L906) | Keep the envelope independent of provider formats. Make session, cause and work identity explicit. Dropping diagnostic provenance must never change correctness. |
| [Compilation and inspection](https://github.com/endograph/projector/blob/314a032/packages/projector/src/compile.ts) | Compile explicit input values. Show which sources, rules and capabilities explain a tool or omission. |
| [Executor packages](https://github.com/endograph/projector/tree/314a032/packages) | Keep provider-specific rendering, streaming and audio in adapters. Exercise text, cascade voice and full-duplex voice from the first prototype. |

## What does multiplayer mean?

Start with a person and a model editing one activity through different views. Let independent sessions collaborate through observations, typed commands and explicitly addressed requests. Then ask whether two people and their assistants could share an itinerary while keeping their private conversations separate.

The [multiplayer notes](./multiplayer.md) explore one history per authorized scope. A host can combine permitted histories without baking user accounts or a general sharing system into core. The [interactive example](./index.html#multiplayer) shows which facts and commands each actor receives.

## Where the framework could stop

**Core** could own the declarations, typed command and frame contracts, projection compiler, inspections and a small reference loop. **Hosts** choose identity, permissions, transaction boundaries, indexes, scheduling, transport and recovery mechanics. **Applications** decide what an activity means, what counts as consent, which effects require reconciliation and what a session feels like. **Executors** translate a projection into provider behavior and return attributable observations.

One personal assistant might use a private history per person. A multiplayer design tool might use a shared project scope with stricter views for guests. Identity, write access, topic boundaries and storage location are independent decisions. One logical history per authorized scope needn't imply a global counter or one permanent process.

A host could still derive every activity from events, retain historical definitions and checkpoint an executor. A simpler host could use transactional records and a bounded dialogue window. Both should be able to run the same activity definitions. The [runtime notes](./runtime.md) explore where that equivalence ends.

## Questions worth answering before an API freeze

1. **What does “state complete” promise?** Is resuming the task sufficient, or must every application support historical reconstruction and forks?
2. **What would we lose with the tree?** Bring an example where inherited scope, nested lifetimes or focus makes a workflow materially easier to author. Could composition handle it without an implicit active specialist?
3. **How much scheduling belongs in core?** Can two different hosts agree on acceptable outcomes without sharing a queue, lease scheme or clock?
4. **Can a typed projection stay useful across radically different clients?** Try one action in a browser, a full-duplex call and a small offline model. Which parts belong in the charter and which belong in the adapter?

The [experiment plan](./experiments.md) suggests ways to change our minds. A good first contribution would be a counterexample, a smaller API sketch or a competing implementation of the same scenario.
