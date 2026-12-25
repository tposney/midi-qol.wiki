# midi-next: extending midi

What a module can plug in, wrap or replace, and how. Background: [Architecture](midi-next-Architecture). Start:
[midi-next](midi-next).

## Which to reach for

| You want to… | Use |
|---|---|
| decide a mechanic (cover, range, who can see whom) | a service provider, or a wrapper around midi's |
| add to a roll or to damage | `rollModifiers`, `rollBonuses`, `damageContributions`, `damageModifiers` |
| do more in every use, or do a step differently | a step: insert, wrap, replace, remove |
| change one use, one activity, one item | the same change as data: `midiOptions.steps`, `midiSteps`, `flags.midi-qol.steps` |
| automate an item without code | entries, written in the editor |
| automate items you don't own | a rule, or an overlay compendium |
| offer a reaction, ask a player | the `responses` service; `MidiQOL.requests` |
| automate a new activity type | `MidiQOL.registerActivityPolicy(type, policy)`, and an `activityCards` contributor |
| let users author your mechanic | `registerAction` (with a DataModel) / `registerEvent`, plus `entryWording` and `entryTriggers` |
| add an optional rule with settings | a rule unit and `MidiQOL.settings.register` |
| animate, play sounds, log | the `midi-qol.cue` hook or a `presenters` contributor |
| watch or record | facts, hooks, `MidiQOL.outcomes`, [`MidiQOL.useTrace`](midi-next-Architecture#a-uses-trace-midiqolusetraceworkflow) |
| add a kind of choice, or a list to choose from | `MidiQOL.choices.registerKind` / `registerSource` |
| decide where a dropped item goes | an `itemDrop` provider (Midi QOL World's puts it on the ground) |

A hook can watch and stop a use; it cannot change what midi does next. If you are setting workflow fields from a
hook to steer midi, you want a step change or a service.

**A service when the question is "what is the answer"; a step change when it is "what happens next".**

## Services

Register in the `midi-qol.registerServices` hook (fired at midi's init with the registry), or later through
`MidiQOL.services`:

```js
Hooks.once("midi-qol.registerServices", services => {
  // A contributor: advantage on an attack, named on the card
  services.register("rollModifiers", "my-module.help", {
    for(query) { return query.kind === "attack" && helped(query) ? [{ effect: "advantage", label: "Help" }] : []; }
  });

  // Wrapping a single service: midi's (or another module's) cover, adjusted
  services.wrap("cover", "my-module.fog", next => ({
    ...next,
    between: query => inFog(query) ? "total" : next.between(query)   // none, half, threeQuarters, total
  }));
});
```

- `register(service, id, provider, { priority, available, label })`. `available: () => boolean` takes a provider
  out when its module is off; `label` is what a settings drop-down shows.
- `wrap` / `unwrap`; `get(service)` (the active single provider with its wrappers); `all` / `entries`
  (contributors); `providers(service)` and `list()` for inspection.
- `isProvider(service, id)`: whether midi is using yours, so your module can stand down its own automation.
- `midi-qol.servicesChanged` fires when a service's providers change.
- A provider or wrapper that throws is skipped and reported in the TroubleShooter.

Each service's types and an example are in `src/module/services/<name>/service.ts`.

## Steps

```js
// A step of your own
MidiQOL.steps.register({
  id: "my-module.drain",
  name: "Drain",                     // its hooks and passes: midi-qol.preDrain / postDrain
  actsOn: ["damage"],                // optional: what kind of use it does work for
  writes: ["damageList"],            // optional: fields it promises to write
  run: async ({ workflow }) => { /* return a step id to branch, nothing to go on */ }
});

// Every use, or the uses `when` picks
MidiQOL.steps.insert({ step: "my-module.drain", after: "midi-qol.AllRollsComplete", source: "my-module",
  when: workflow => workflow.item?.system.identifier === "vampire-bite" });   // by identifier: names are translated
MidiQOL.steps.replace({ target: "midi-qol.ApplyDynamicEffects", step: "my-module.myEffects", source: "my-module" });
MidiQOL.steps.wrap({ target: "midi-qol.WaitForSaves", wrapper: "my-module.timer", source: "my-module" });   // calls next()
MidiQOL.steps.remove({ target: "midi-qol.ConfirmRoll", source: "my-module" });
MidiQOL.steps.removeChanges("my-module");   // undo everything a source added
```

An insert may anchor on a coarse point instead of a named step: `after: "midi-qol.damage"`,
`before: "midi-qol.saves"` (`prepare`, `targeting`, `choices`, `validate`, `utility`, `attack`, `hits`,
`damageRoll`, `saves`, `damage`, `effects`, `finish`, `complete`).

### The same change as data

| Layer | Where | Applies to |
|---|---|---|
| One call | `midiOptions.steps` | that use |
| One activity | the activity's `midiSteps` | every use of the activity |
| One item | `flags.midi-qol.steps` | every use of the item |
| Every use | `MidiQOL.steps.insert/replace/wrap/remove` | all, or those `when(workflow)` picks |

```js
MidiQOL.completeActivityUse(activity, { midiOptions: { steps: [{ kind: "remove", target: "midi-qol.ConfirmRoll" }] } });
```

- **Narrowest wins** for replace and remove: call, activity, item, global; within a layer the higher `priority`,
  then the earlier. Inserts and wraps all run, broadest first.
- A loser of a conflict is listed in the TroubleShooter, as is a replacement whose `writes` leaves out a field the
  replaced step writes.
- A change registered after a use started applies to later uses.
- A use that needs a step not registered on a client stops and says which step.

### Flows

`MidiQOL.flows.list()` gives each flow's steps; `MidiQOL.flows.preview(activity)` shows what a use of an activity
would run with every change applied. A module claims uses for a flow of its own through the `useFlow` service.

### Reactions

Reactions are steps run where the reaction is asked: `midi-qol.reaction.preAttack`, `.attacked`, `.hit`, `.missed`,
`.damaged`, `.healed`, `.save`, `.saveSuccess`, `.saveFail`. Wrap one to change how a reaction is asked; register
with `responses` to offer one. midi puts every contributor's candidates in a single prompt.

## Working with a use

| To… | Use |
|---|---|
| find a use | `MidiQOL.Workflow.getWorkflow(id)`; `workflow.currentStep` |
| watch or stop it | the `midi-qol.pre<Step>` / `post<Step>` hooks (returning `false` cancels) |
| move it | return a step id from your step; `workflow.performState(stepId)`; `workflow.resume(event)` |
| read what happened | `MidiQOL.outcomes(workflow)`: per target, the attack, the save, the damage rolled / applied / prevented, the effects |
| read facts about it | `MidiQOL.tags.get(workflow, name, target?)`; `MidiQOL.tags.register(name, definition)` adds yours |
| know why it came out so | `MidiQOL.why(workflow)` |
| know what it would do | `MidiQOL.preview(activity, targets)` |
| see what ran | [`MidiQOL.useTrace(workflow)`](midi-next-Architecture#a-uses-trace-midiqolusetraceworkflow): the steps, their timing, whose change acted on each; with fixed dice ([`workflowOptions.fixedDice`](midi-next-Architecture#fixed-dice-workflowoptionsfixeddice)) a use is repeatable |
| ask a player | `MidiQOL.requests.ask(user, { type, data, timeoutMs, fallback, gmChoices })` |
| hold it for the GM | `MidiQOL.holds` |
| make it later | `MidiQOL.deferred` |
| trigger another activity | `workflow.triggerActivity(spec)` |
| read a use from a fact | every fact about a use carries `workflowId` and `messageUuid` (its chat card); `Workflow.cardView(workflowId)` reads the use as it ran |
| know when a rule was checked | the `midi-qol.entryChecked` hook, once per check, with the use's choices |

## Entries from a module

`MidiQOL.entries`: `registerEvent`, `registerAction`, `run(eventId, context)` to raise an event of your own,
`collect`, `state`, `toggles`, `takeAction`, `events()`, `actions()`.

A new action, with the form the editor draws for it. An action is flat data (`{ type: "summonWolves", count: 2,
to: "self" }`); its fields are a Foundry DataModel, and `MidiQOL.entries.fields()` gives midi's own field classes
(formulas, lists, combos, conditions):

```js
const f = foundry.data.fields;
class SummonWolvesModel extends foundry.abstract.DataModel {
  static defineSchema() {
    return {
      count: new f.StringField({ required: false, blank: true, label: "Count" }),
      to: new f.StringField({ required: false, blank: true, label: "Beside", choices: { self: "self", target: "target" } })
    };
  }
}
MidiQOL.entries.registerAction("summonWolves", async ({ action, found, context, conditionData }) => {
  // action.count, action.to; found.actor is whose rule it is; context.workflow, context.target, context.event
  return { success: true };                       // picks `then` / `else`; add rolled: "save" | "check" | "attack" for that roll's pair
}, { label: "Summon wolves", model: SummonWolvesModel, initial: { count: "2", to: "self" } });
```

The action's words in the sentence view come from a `sentence` function or sentence templates in your lang file
(`templates`, `variants`). Midi QOL World's object actions (`src/genericActions/behaviour.ts`) are a complete example.

Registering a type that already exists replaces that action: the new handler is given the previous one as `run.base`,
to hand on what it doesn't do itself, and its model, label and words replace the previous ones; without a `priority` it
keeps the previous one's. The function `registerAction` returns puts the previous handler back. Midi QOL World's `show`
works this way: the object's scene documents through the GM, anything else to midi's `show`. To add fields to an action
without replacing it, use `extendAction`.

```js
MidiQOL.entries.registerAction("show", run => run.action.documents?.length ? showSceneDocuments(run) : run.base?.(run), { label: "Show or hide", model: ShowModel });
```

A new event, offered in the trigger picker and raised by your code:

```js
MidiQOL.entries.registerEvent("my-module.howls", { label: "A creature howls" });
MidiQOL.services.register("entryTriggers", "my-module", {
  groups: home => home === "effect" ? [{ label: "My Module", choices: [{ event: "my-module.howls", who: "bearer", label: "the bearer howls" }] }] : []
});
await MidiQOL.entries.run("my-module.howls", { actor, event: { volume: 3 } });
```

## The editor's vocabulary

The editor has no vocabulary of its own: every word, list and choice comes from a contributor service, midi's own
included.

```js
MidiQOL.services.register("entryWording", "my-module", {
  action: (action, key) => key === "summonWolves" ? `summon ${action.count} wolves` : undefined,
  event: (eventId, subject) => eventId === "my-module.howls" ? `${subject} howls` : undefined
});
```

| Service | Adds |
|---|---|
| `entryWording` | how an action or event reads as a phrase |
| `entryTriggers` | events offered in the "When…" picker |
| `entryOptions` | values in a named list (`damageTypes`, `conditions`, `statuses`, `macros`…), or a list of your own |
| `entryRecipes` | rule templates offered where an entry is added |
| `entryAutomations` | a description of your module's code-based automation on a document |
| `promptControls` | a control in a prompt's row, for an offered entry or an optional bonus |

For wording the first answer wins, midi's last, so a module can reword midi's actions. For lists and rule templates the answers are merged, a module's replacing midi's of the same id.

## Automating content you don't own

```js
MidiQOL.rules.register("my-module", {
  identifier: "hunters-mark", rules: "2024",
  entries: [...],                                             // as the item's own
  effects: [{ match: { id: "<the effect's id>" }, entries: [...] }]    // by id: also matches its applied copies
});
```

Or ship overlay items in a compendium and mark the pack in your manifest (`flags.midi-qol.overlays: true`), or call
`MidiQOL.rules.registerOverlays(packId, moduleId)`. See
[Authoring and overlays](midi-next-Authoring-and-Overlays).

A rule applies unless something else already automates the item (its own entries, a macro, CAT, CPR).

### The same item under another identifier

An importer or another compendium may give an item a different identifier from the one its rule or overlay is filed
under (D&D Beyond's `potion-of-healing-greater`, dnd5e's `greater-potion-of-healing`). An alias says the two are the
same item:

```js
const off = MidiQOL.rules.aliases.register("my-module", { "potion-of-healing-greater": "greater-potion-of-healing" });
```

- An item is looked up under its own identifier first, then under the one it is an alias of (followed once).
- Rules, overlays and a creature's settings for the item all follow the alias.
- Of two sources naming the same identifier, the higher priority source's alias stands.
- `MidiQOL.rules.for(item)` returns `alias` (the item's own identifier) beside the rule's; the automation report
  shows "as <identifier>".
- `MidiQOL.rules.aliases.of(identifier)` and `.registered()` read them; `off()` takes a source's table away.

An alias only gets the item matched. An overlay that changes a field of one activity still needs that activity (by its
id) on the item, and is reported as a misfit without it.

## Other registrations

- **Activity types**: `MidiQOL.registerActivityPolicy(type, policy)`.
- **Optional rules and settings**: a rule unit beside midi's (`MidiQOL.optionalRules`), with settings shown in
  midi's settings (`MidiQOL.settings.register`).
- **Generic actions**: `MidiQOL.genericActions.register(id, definition)`: an action offered from the token HUD, with
  its cost.
- **Economy kinds**: a new kind of action in the ledger (`MidiQOL.economy`).
- **HUD roles**: a module fills the action bar, the party or the turn order role. Entries of midi's own hub's
  right-click menu come from the `getMidiHubContextOptions` hook.
- **Reactions outside a use**: `MidiQOL.reactions.offerOpportunity` offers a creature its reaction against another
  (Midi QOL World's caught pickpocket).
- **Items**: `MidiQOL.items` (dropping held items through the `itemDrop` service).
- **Choices**: `MidiQOL.choices.registerSource(id, ...)` adds where a choice's options come from (midi's: lists,
  settings, items, statuses, targets, effects, part types); `registerKind(id, ...)` adds a preset of a choice's fields
  (source, table, multiple, filter, selected, who is asked).
- **Overlay packs**: above.

## The contract

- Check `MidiQOL.apiVersion` (semver) rather than midi's version; `MidiQOL.isRunning()` says midi has finished
  setup.
- Rely only on what `docs/surface.json` lists.
- `@midi-qol/types` is the type package; `@midi-qol/check` checks a module's source against the published names
  (`npx midi-qol-check src`, in CI). Both are public scoped packages, not yet published to npm.
- 14.x API, hooks and passes are kept with their deprecation dates.

## Worked examples in midi's source

`src/plugins/` holds plugins written on the public API only: the combat recorder, the Automated Animations
presenter, roll statistics.
