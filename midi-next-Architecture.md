# midi-next: architecture

How midi-next (midi-qol 14.20, Foundry 14, dnd5e 6.1) is built and how its parts fit together, with the emphasis on
what changed from midi-qol 14.x (14.6/14.7). For people who write modules, macros or automation against midi. Start:
[midi-next](midi-next). How to use each mechanism: [Extending midi](midi-next-Extending) and
[Facts and points][facts].

## Contents

1. [The picture](#1-the-picture)
2. [What changed, in one table](#2-what-changed-in-one-table)
3. [The workflow: how a use runs](#3-the-workflow-how-a-use-runs)
4. [Four ways in: services, points, facts, rules](#4-four-ways-in-services-points-facts-rules)
5. [Services](#5-services)
6. [Points and facts](#6-points-and-facts)
7. [Rules (entries), overlays and the on-use table](#7-rules-entries-overlays-and-the-on-use-table)
8. [Asking people](#8-asking-people)
9. [The turn](#9-the-turn)
10. [Presentation and explanation](#10-presentation-and-explanation)
11. [Nearer to dnd5e](#11-nearer-to-dnd5e)
12. [Settings](#12-settings)
13. [Companion modules](#13-companion-modules)
14. [The contract](#14-the-contract)
15. [Testing](#15-testing)
16. [Reference](#16-reference)

## 1. The picture

The layers, top to bottom:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "primaryColor": "#e3edfb", "primaryTextColor": "#12263f", "primaryBorderColor": "#5b84c4", "lineColor": "#7a8799", "clusterBkg": "#f7f9fc", "clusterBorder": "#c3cedd", "edgeLabelBackground": "#ffffff", "tertiaryColor": "#f7f9fc"}, "flowchart": {"nodeSpacing": 30, "rankSpacing": 45, "padding": 12}}}%%
flowchart TB
  subgraph L1["Who extends midi"]
    direction LR
    mods["Modules"]:::ext
    content["Content:<br/>items, overlays"]:::ext
  end
  subgraph L2["Four ways in"]
    direction LR
    services["Services<br/>answer a question"]:::way
    points["Points<br/>step in before"]:::way
    facts["Facts<br/>react after"]:::way
    rules["Rules<br/>behaviour as data"]:::way
  end
  subgraph L3["The engine"]
    direction LR
    use["A use:<br/>flow of steps"]:::core
    requests["Request core:<br/>asking players"]:::core
    turn["The turn:<br/>economy, movement"]:::core
  end
  subgraph L4["Underneath"]
    direction LR
    card[("Chat card:<br/>the use's state")]:::base
    dnd5e["dnd5e 6.1<br/>Foundry 14"]:::base
  end
  L1 --> L2 --> L3 --> L4
  classDef ext fill:#ece6f8,stroke:#7b61b5,color:#2b1d52
  classDef way fill:#dcf1ec,stroke:#3f8f7b,color:#123d33
  classDef core fill:#e3edfb,stroke:#5b84c4,color:#12263f
  classDef base fill:#eceff3,stroke:#7a8799,color:#27323f
```

How a use meets the four ways in:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "primaryColor": "#e3edfb", "primaryTextColor": "#12263f", "primaryBorderColor": "#5b84c4", "lineColor": "#7a8799", "clusterBkg": "#f7f9fc", "clusterBorder": "#c3cedd", "edgeLabelBackground": "#ffffff", "tertiaryColor": "#f7f9fc"}, "flowchart": {"nodeSpacing": 30, "rankSpacing": 45, "padding": 12}}}%%
flowchart TB
  use["A use runs a step"]:::core
  use -->|"before and after it"| points["Points"]:::way
  use -->|"asks during it"| services["Services"]:::way
  use -->|"when it is done"| facts["Facts"]:::way
  points -->|"rules at points"| rules["Rule engine"]:::way
  facts -->|"rules on facts"| rules
  rules -->|"its actions are contributions"| services
  use -->|"written at each wait"| card[("Chat card")]:::base
  classDef ext fill:#ece6f8,stroke:#7b61b5,color:#2b1d52
  classDef way fill:#dcf1ec,stroke:#3f8f7b,color:#123d33
  classDef core fill:#e3edfb,stroke:#5b84c4,color:#12263f
  classDef base fill:#eceff3,stroke:#7a8799,color:#27323f
```

Read it from the middle: a **use** of an activity runs a **flow** of steps. Around each step it raises **points**,
where code and rules may change or stop it. Inside the steps it asks **services** questions (cover, range, roll
bonuses, damage modifiers), and anyone may answer. When something has happened (a creature damaged, a spell cast) it
raises a **fact** for observers. **Rules** are content: data on items and effects that the rule engine runs at
points and facts, and whose actions are themselves service contributions or step changes. The **chat card** holds the
use, so it survives a reload. Underneath, **dnd5e** does what dnd5e does.

## 2. What changed, in one table

| | midi-qol 14.x | midi-next |
|---|---|---|
| A use | A state machine inside `Workflow.ts` (`WorkflowState_*` methods found by name), changed by subclassing or patching | A **flow** of registered **steps**, run by a small pure engine; modules insert, replace, wrap or remove steps |
| Where it lives | In memory; 14.6/14.7 store most fields on the card and can rebuild a waiting use | On its **card**: state, per-token records, its flow, its step changes and the step it waits in |
| Reacting to a use | `midi-qol.pre<State>` / `post<State>` hooks, onUse macro passes | **Points** (`use.pre<Step>`, `use.<pass>`, `target.<pass>`), each waited for; the hooks and passes are midi's handlers on them |
| Observing | Hooks fired on one client | **Facts**: raised once, on every client, a handler says which client runs it |
| A mechanic (cover, range, flanking, saves, reactions) | midi's code with particular modules written in | A **service**: midi asks whoever is registered; midi's answer is one provider |
| An optional rule | `checkRule` branches in the workflow | A provider registered while its setting is on (flanking, nearby foe, critical saves, active defence) |
| An item's behaviour | A macro (onUse, DamageBonusMacro, OverTime strings, ItemMacro) | **Rules**: data on the item, its activities and effects, or added by an **overlay**; macros still run, through the rule engine |
| Prompts and sockets | Each feature's own dialog and socket call | One **request core**, one **responses** prompt per player, GM work over Foundry's queries |
| Activities | 12 midi activity classes replace dnd5e's in `CONFIG` | dnd5e's own classes, with midi's behaviour wrapped onto them; a module's type is adopted by a policy |
| Damage | midi computes and writes HP itself | dnd5e's `applyDamage`; a use's damage rolls are dnd5e damage messages |
| Action economy | Reaction / bonus action markers, checked in places | An **economy ledger** with kinds, costs and issues; a **turn model** says what is legal now |
| Settings | One long configuration app | A settings registry and table, a Midi rules tab, profiles; modules' settings in their own tab |
| Public surface | ~150 exports, undocumented hooks | `docs/surface.json`: 255 API names, 124 hooks, 44 services, 30 steps, 6 flows, 57 events, 37 actions, 49 tags, 232 flags; tests fail when it and the code disagree; `apiVersion` 2.0.0 |
| Size | One module | midi-next plus companion modules: content, editor, world interactions, HUD and others moved out |

## 3. The workflow: how a use runs

The workflow is the part that changed most. The class is still `Workflow`, still the object macros are given, and
the 14.x step names, hooks and macro passes are kept. What drives it is different.

### 3.1 14.x: a state machine in one class

In 14.x a use was a `Workflow` whose states were its own methods, `WorkflowState_<Name>` (29 in 14.7's base class, more overridden in subclasses). The
state table was built by reflecting over the prototype for methods with that prefix. `performState` looped:

1. fire `midi-qol.post<Old>` (hooks that could return false to stop the use) and the onUse macros for that pass;
2. fire `midi-qol.pre<New>` and its macros;
3. call the state method, which did its work and **returned the next state method**, or `WorkflowState_Suspend` to
   wait for a roll or a person;
4. repeat, until `Completed`.

Variants were subclasses overriding state methods: `SavesFirstWorkflow`, `ActiveDefenceWorkflow`,
`DamageOnlyWorkflow`, `TrapWorkflow`, `DummyWorkflow`. A module that wanted the flow to go differently had a few
options, none of them designed for it:

- a hook returning false (stops the use, can't redirect it);
- an onUse macro at a pass, changing workflow fields and hoping later states read them;
- `workflowOptions` flags that particular states checked;
- libWrapper on a `WorkflowState_` method of the prototype, which changes every use and breaks when the method changes.

Which state followed which was spread through the state methods themselves, and settings were read inside them
(`checkRule` branches), so an optional rule was a branch, not a unit. Reactions were asked from inside states by
`doReactions`. 14.6/14.7 added storing most of a use's fields on its card, so a use waiting for a roll could be
rebuilt after a reload and resumed by the roll's event.

### 3.2 midi-next: flows of registered steps

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "primaryColor": "#e3edfb", "primaryTextColor": "#12263f", "primaryBorderColor": "#5b84c4", "lineColor": "#7a8799", "clusterBkg": "#f7f9fc", "clusterBorder": "#c3cedd", "edgeLabelBackground": "#ffffff", "tertiaryColor": "#f7f9fc"}, "flowchart": {"nodeSpacing": 30, "rankSpacing": 45, "padding": 12}}}%%
flowchart TB
  start(["activity.use()"]):::ext --> wrap["midi's use wrap:<br/>targets, consumption"]:::core
  wrap --> flowq{"useFlow:<br/>which flow?"}:::way
  flowq --> assemble["Assemble step changes:<br/>global, item, activity, call"]:::core
  assemble --> engine["Step engine"]:::core
  engine --> step["Around each step:<br/>post point, inserted steps,<br/>pre point, run"]:::core
  step -->|"next step"| engine
  step -->|"Suspend"| wait[("Card written:<br/>where it waits")]:::base
  wait -->|"roll, answer, release"| engine
  step -->|"abort or cancel"| finish["RollFinished, Cleanup"]:::core
  engine -->|"Completed"| done(["use.completed fact"]):::way
  classDef ext fill:#ece6f8,stroke:#7b61b5,color:#2b1d52
  classDef way fill:#dcf1ec,stroke:#3f8f7b,color:#123d33
  classDef core fill:#e3edfb,stroke:#5b84c4,color:#12263f
  classDef base fill:#eceff3,stroke:#7a8799,color:#27323f
```

**Steps are registered.** midi's steps are `midi-qol.<Name>` in a registry; their bodies are functions in
`workflowSteps/`, not workflow methods. The `WorkflowState_*` names remain only as forwarders for old callers. A
module registers its own with `MidiQOL.steps.register({ id, run, reads, writes, actsOn })`.

**A flow is a list.** A flow names the steps a kind of use visits, in their usual order:

```
NoAction → Start → Transform → PlaceEmanation → AwaitTemplate → TemplatePlaced → AoETargetConfirmation
→ Choices → ValidateRoll → PreambleComplete
→ WaitForUtilityRoll → UtilityRollComplete → RollTable
→ WaitForAttackRoll → AttackRollComplete
→ WaitForDamageRoll → ConfirmRoll → RollConfirmed → DamageRollStarted → DamageRollComplete
→ WaitForSaves → SavesComplete
→ AllRollsComplete → ApplyDynamicEffects → RollFinished → Cleanup → Completed        (Abort, Cancel: any flow)
```

| Flow | Used for | Differs by |
|---|---|---|
| `midi-qol.standard` | most uses | the list above |
| `midi-qol.savesFirst` | the *saves before damage* setting | saves before the damage roll |
| `midi-qol.activeDefence` | the active defence optional rule (an attack) | the target rolls a defence instead of the attacker's roll; a provider of the rule, not a core class |
| `midi-qol.damageOnly` | `DamageOnlyWorkflow` (damage from a macro or rule) | Start, then straight to the tail |
| `midi-qol.damageReroll` | an ordinary use rolling only its damage (`damageOnly`) | damage, saves, tail |
| `midi-qol.trap` | `TrapWorkflow` | template, attack, saves and damage without a user's activity use |

**Which flow is a service.** Before a use starts, the `useFlow` contributors may claim it (highest priority first):
midi's active defence and saves-before-damage claim it this way, and a module can add a flow of its own with a
workflow class naming it (`static flowId`). The card records the flow.

**Steps still choose what follows.** A step's run returns the next step's id (a branch), nothing (carry on), or
`midi-qol.Suspend` (wait; resuming runs the step again). So a flow's list is the steps it *can* visit; settings that
skip a roll are still the step's decision. What changed is that the list, the steps and the changes to them are
data a module can see and alter, and `MidiQOL.flows.preview` shows what a use would run.

**Flow variants** replace subclass overrides: a flow may give a step its own implementation under the same id
(`registerFlowVariant(flow, step, run)`, with `base()` running the ordinary one). The step keeps its hooks, points and
any module's changes, which an overridden 14.x method didn't.

### 3.3 Changing a use's steps

Four kinds of change, at four layers:

| Change | Does | Anchors on |
|---|---|---|
| `insert` | runs a step before or after another | a fine step, or a **coarse** step (`midi-qol.damage`: before its first fine step, after its last) |
| `replace` | runs a step instead of another | a fine step |
| `wrap` | runs a step around another (it calls `next()`) | a fine step |
| `remove` | skips a step: the use goes on to the next in its flow (steps inserted around it still run) | a fine step |

Coarse steps group the fine ones: `prepare`, `targeting`, `choices`, `validate`, `utility`, `attack`, `hits`,
`damageRoll`, `saves`, `damage`, `effects`, `finish`, `complete`, `abort`. A module inserting "after the damage" names
`midi-qol.damage` and isn't broken when midi splits or renames a fine step.

| Layer | Set by | Example |
|---|---|---|
| global | a module: `MidiQOL.steps.insert/replace/wrap/remove`, optionally with `when(workflow)` | a cover module adds a step to every attack |
| item | `flags.midi-qol.steps` on the item | an item that skips its own damage roll |
| activity | the activity's `midiSteps` | one activity of an item with its own extra step |
| call | `completeActivityUse(activity, { midiOptions: { steps: [...] } })` | a macro running a use with a step removed |

Narrowest wins (call, activity, item, global), then higher priority, then the order made; a replace or remove that
loses to another is reported as a conflict. A use's changes are **assembled when it starts and stored on its card**
(`stepChanges`), so a rebuilt use runs the same steps; a move through inserted steps that suspends is stored too
(`stepMove`). `MidiQOL.steps.removeChanges(source)` takes a module's changes away.

Midi uses the same mechanism for its own features: the GM's **holds** and **deferred uses** (Readied Actions) are
steps inserted by global changes for the uses they apply to.

### 3.4 The engine

`steps/engine.ts` is about 170 lines and pure: everything it does to the world goes through a host (the workflow), so
Vitest drives it with fake steps. On each move from one step to another it runs, in order:

1. the old step's post point (`use.post<Old>`);
2. steps inserted after the old step and before the new one;
3. the new step's pre point (`use.pre<New>`);
4. the step: its replacement if any, inside its wraps (outermost first), or the flow's variant.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "primaryColor": "#e3edfb", "primaryTextColor": "#12263f", "primaryBorderColor": "#5b84c4", "lineColor": "#7a8799", "clusterBkg": "#f7f9fc", "clusterBorder": "#c3cedd", "edgeLabelBackground": "#ffffff", "tertiaryColor": "#f7f9fc"}, "flowchart": {"nodeSpacing": 30, "rankSpacing": 45, "padding": 12}}}%%
flowchart TB
  a["Step A returns<br/>'go to B'"]:::core --> p1["Point use.postA<br/>onUse table, rules, cues, hooks"]:::way
  p1 --> ins["Steps inserted<br/>after A and before B"]:::core
  ins --> p2["Point use.preB"]:::way
  p2 --> w["B's wraps, outermost first"]:::core
  w --> b["B, its replacement,<br/>or the flow's variant"]:::core
  b -->|"returns the next step"| next(["on to the next move"]):::base
  p1 -.->|"cancel"| fin(["RollFinished"]):::base
  p2 -.->|"cancel"| fin
  classDef ext fill:#ece6f8,stroke:#7b61b5,color:#2b1d52
  classDef way fill:#dcf1ec,stroke:#3f8f7b,color:#123d33
  classDef core fill:#e3edfb,stroke:#5b84c4,color:#12263f
  classDef base fill:#eceff3,stroke:#7a8799,color:#27323f
```

A point cancelled (a hook returning false, a handler calling `cancel()`) ends the use with the outcome *cancelled*
and goes on to `RollFinished`, so it still cleans up; an abort sends it to `Abort`. A step that suspends ends the run
and the card is written; if the event it waits for arrived while it ran, the engine goes straight on. Each run counts
its transitions and stops a use that loops.

### 3.5 Points around every step

Every step has a point before and after it, `use.pre<Name>` and `use.post<Name>`, named as its 14.x hook and macro
pass were. The 17 use-level onUse passes (`preActiveEffects`, `preDamageApplication`...) are points `use.<pass>`, and
the 14 passes on a target (`isAttacked`, `isHit`, `isSave`...) are points `target.<pass>`. What midi did at those
places is now handlers on the point, in the order it always ran:

| Handler | Priority |
|---|---|
| the onUse macro table (run through the rule engine) | 400 |
| rules whose event is this point | 300 |
| cues (presentation) | 200 |
| the `midi-qol.pre<Name>` / `post<Name>` hooks | 100 |
| a module's handler at default priority | after these |

Because the hooks and passes belong to the step's *name*, a replaced or wrapped step keeps them. A use run with
`workflowOptions.quiet` (`"others"` or `"all"`) leaves out what its profile says (one table, `QUIET_PROFILES`), for
uses a rule or macro makes on the side. The step hooks are deprecated in favour of the points; see
[Deprecations][deprecations].

### 3.6 A step's contract

Each step declares what it `reads` and `writes` (midi's steps through one table, `SHARED_FIELDS`) and what it
`actsOn` (attack, damage, healing, save, check, utility roll, area, transform). The activity-type table built from
this says which steps act for which dnd5e activity type; the TroubleShooter and the which-mechanism guide read it,
and a replacement step can be checked against what the step it replaces promised to write.

### 3.7 Reactions are steps

Reactions are asked at points inside steps (hit, missed, damaged, saved...). Each trigger is a row of one table
(`steps/reactionTriggers.ts`): its name, the label a reaction's condition reads, the prompt's text, the rule event
raised, and an **inline step** `midi-qol.reaction.<name>` run where it is asked. A use's step changes apply to those
too, so a module can wrap or replace how one trigger is asked. Who is offered what is the `responses` service
(section 8).

### 3.8 The card is the use

A use's state is a data model on its card: `system.midi.state` (scalars only the card can supply: criticals,
options, added activities, choices, redirections, holds, the GM's edits, damage messages, step changes and the step
move) and `system.midi.records` (one record per token, keyed by scene and token id: target, hit, saved, damage
tray matches). Rolls are read back from the card and the use's dnd5e damage messages.

- A use carries on after a reload and can be continued from another client; a held or readied use is listed and
  released from any client.
- `Workflow.getWorkflow(cardUuid)` gives the use from its card (read-only by default); during a use before its card
  exists, `Workflow.workflowFor(activity)`.
- A use rebuilt from the card has what the in-memory one had: `MidiQOL.outcomes(workflow)` gives the same answer in
  flight and afterwards.
- Targets are `TokenDocument`s throughout (`TokenDocumentSet`). A use's targets are its own: after it starts it
  doesn't read or change the user's targets.

### 3.9 Moving code from 14.x

| You did, in 14.x | In midi-next |
|---|---|
| `Hooks.on("midi-qol.preAttackRollComplete", …)` | still works; prefer `MidiQOL.interception.register("use.preAttackRollComplete", …)` |
| `Hooks.on("midi-qol.RollComplete", …)` to observe | the fact `use.completed` (or `use.ended`, always last) |
| an onUse macro at a pass | still runs, through the rule engine; or a rule at that point |
| libWrapper on `Workflow.prototype.WorkflowState_X` | `MidiQOL.steps.wrap({ target: "midi-qol.X", … })` |
| a `Workflow` subclass overriding states | a step change, or a flow with variants claimed through `useFlow` |
| `workflowOptions.noOnUseMacro` | `workflowOptions.quiet` |
| `game.user.targets` during a use | `workflow.targets` (TokenDocuments) |
| `Workflow.getWorkflow(activityUuid)` | `Workflow.workflowFor(activity)` during the use, `getWorkflow(cardUuid)` after |

## 4. Four ways in: services, points, facts, rules

midi-next has three contracts for code, plus rules for content. Each has one job:

| | Service (contribution) | Point (interception) | Fact | Rule |
|---|---|---|---|---|
| Use it to | answer a question midi asks | change or stop something before it happens | react after something happened | give content behaviour without code |
| Who calls | midi asks; providers return a value | midi raises; handlers run in turn, each awaited | raised once at its source | the rule engine, at a point or fact |
| May change the outcome | yes, by its answer | yes, what the point allows, or cancel | no | yes, through its actions |
| Runs on | where midi asks | the client where it happens (target points: optionally the target owner's) | every client; the handler picks `gm`, `owner`, `user` or `all` | a use's client for its events; for world events, the client responsible for the creature |
| Example | a cover value, a roll bonus, a damage modifier | `use.preDamageRollComplete`, `concentration.check` | `creature.damaged`, `spell.cast` | "when the bearer is hit, if…, deal 1d6 necrotic" |

[Which mechanism to use][which] has the decision table.

## 5. Services

A service is a named question midi asks. There are 44, on one registry (`MidiQOL.services`).

- **Single** services have one answer: the provider a setting selects, else the highest priority one available.
  Others **wrap** it to adjust its answer. Cover, range, distance, perception, flanking, save requests, target
  confirmation.
- **Contributor** services ask every provider and combine the answers. Roll modifiers, roll bonuses, damage
  contributions, damage modifiers, responses, presenters, and the editor's vocabulary.

| For | Services |
|---|---|
| Rules questions | `cover`, `range`, `distance`, `perception`, `flanking`, `revealPolicy`, `attackOutcome`, `saveOutcome` |
| Rolls and damage | `rollModifiers`, `rollBonuses`, `bonusPrompt`, `promptControls`, `diceReroll`, `damageContributions`, `damageModifiers` |
| Asking people | `rollRequests`, `responses`, `targetConfirmation`, `chooseTokens` |
| Areas, objects and interactions | `areaTargets`, `areaTargetRules`, `objectTargets`, `searchables`, `interactionAccess`, `interactionReach`, `interactionTarget`, `itemDrop` |
| The shape of a use | `useFlow`, `multiattack`, `forcedMovement`, `deferredTriggers`, `weaponMastery` |
| Presentation and record | `presenters`, `tokenVisuals`, `tokenNames`, `combatRecord`, `statistics` |
| Configuration | `settingNeeds`, `conditions` |
| The entry editor | `entryWording`, `entryTriggers`, `entryOptions`, `entryRecipes`, `entryAutomations` |

- **Integrations are providers.** Cover modules, Monk's TokenBar, Flash Rolls, Epic Rolls and CAT's push and pull are
  registered providers, not special cases in midi's code.
- **midi's optional rules are providers**, registered while their setting is on and replaceable under the same id.
- **A failing provider is contained**: skipped, and reported in the TroubleShooter with a count.
- **Everything is attributed**: a contribution carries a label, so the card can say where each part of a roll, each
  source of advantage and each change to damage came from (`MidiQOL.why(workflow)`).
- **One roll bonus engine.** `rollBonuses` gathers midi's `optional.*` flags, rules offered as bonuses and modules'
  bonuses into one prompt per roll, with one budget across its phases (contract 5).

## 6. Points and facts

**Points** (`MidiQOL.interception`) are named places where something is about to happen. Handlers run higher
priority first, each awaited, and may change what the point allows or cancel. Besides a use's points (section 3.5):
`concentration.check`, `deathSave.roll`, `opportunity.provoke`, `reaction.spend` and `rule.action` (a rule's action
about to run). midi's own rules sit on them as handlers (Disengage and `noOpportunityAttacks` on
`opportunity.provoke`, `noDeathSaves` on `deathSave.roll`).

**Facts** (`MidiQOL.facts`) are raised once, after the event, wherever it came from: a use, dnd5e's own card, a sheet
edit, another module. A handler gets a frozen payload of uuids and numbers, never a live workflow, and says which
client runs it. There are 16: `creature.hp.changed`, `creature.damaged`, `creature.healed`, `creature.tempHealed`,
`attack.rolled`, `activity.used`, `spell.cast`, `use.attackRolled`, `use.damageRolled`, `use.completed`, `use.ended`,
`concentration.started`, `concentration.ended`, `concentration.rolled`, `deathSave.rolled`, `rule.action.ran`.

Both declare **roles**, so a handler can be narrowed with `about: { actor: uuid }`, and both have `once` (with a
remover, dropped when its use ends or its document goes) and, for facts, `next` (a promise). Effects that end on an
event (zero HP, damaged, healed) end from facts, as they always ended outside a use; use-bound ones (1 attack, 1 hit)
stay in the use's steps. Details: [Facts and points][facts].

## 7. Rules (entries), overlays and the on-use table

A **rule** (stored as an *entry*) is a piece of behaviour as data: **on** an event, for **who**, **if** a condition,
within a **limit**, **do** these actions. Rules live on items, activities and effects, on world objects (Midi QOL
World), and on actors when an effect gives them (`flags.midi-qol.entries`).

- **57 events**: a use's points (hit, missed, damaged, saved, casts, attacks), what happens to a creature (droppedToZero,
  bloodied, dies), time (turn start and end), movement and areas; and any point or fact by name (`point:<id>`,
  `fact:<id>`).
- **37 actions**, each a contribution to a service or a step change: `modifier` answers `rollModifiers`, `damage` is
  a `damageContributions` contribution, `bonus` is offered through `rollBonuses`. Nothing a rule does bypasses the
  services, so its result is attributed and explained as a module's would be. Modules add events, actions and fields
  (`MidiQOL.entries.registerEvent`, `registerAction`, `extendAction`).
- **Who answers an event** is a registry filled as documents are prepared: per event, the uuids of the items, effects
  and objects with rules for it. No scan of every actor at each event.
- **World events run once.** Events not raised by a use (dropped to zero, bloodied, facts) run the rules of a creature only on the client responsible for it (its active player owner, else the active GM).
- `OverTime` effect strings, an activity's Trigger Activity and the on-use macro table are **read as rules** and run
  by the same engine. The table is still stored as the table; the `flags.midi-qol.onUseMacroName` flag is deprecated
  (removed in 14.22).
- **Overlays** attach rules and changes to an existing item (one automation per item), so a book's item is automated
  in place; Midi QOL Content ships 70.
- The editor shows a rule as a sentence, a form or JSON; Midi QOL Editor adds the whole-item view.

Formats: [Rules](midi-next-Rules), [Item specification](midi-next-Item-Specification),
[Authoring and overlays](midi-next-Authoring-and-Overlays).

## 8. Asking people

- **The request core** (`MidiQOL.requests`) asks a user something with a deadline midi keeps. The first answer wins:
  the player, a GM answering for them, the time-out, or a disconnect. Saves, checks, reactions, approvals and choices
  all go through it.
- **The responses service** gathers everything a creature could do at a point (reactions, bonuses, rules offered,
  a module's offers) into **one prompt per player**, with shared costs: rows drawing on the same reaction, bonus
  action, uses or slot are limited to what is left.
- **Holds** stop a use at a point for the GM (after the attack, saves or damage roll, before effects), who may change
  the outcome before releasing it. **Deferred uses** pay now and start when released (the Ready action).
- **GM actions** go through Foundry's queries (`midiQueries`). socketlib remains a dependency for `MidiQOL.socket()`
  and modules that call it.

## 9. The turn

- **An economy ledger** (`services/economy`): actions, bonus actions and reactions (and kinds a module adds) spent,
  refunded and reset in one place, with cost and issue contributors. The markers on the actor are the ledger's view.
- **A turn model**: the movement budget, what is legal now and the reasons it isn't; attack and action limits.
- **Hands**: which weapons are held, and what switching costs.
- **Interactions**: registered things a creature can do to a token, door or object (Hide, Search, Grapple, Shove,
  Help, doors), with reach and access as services.

midi's hub, Midi QOL DAS HUD and Argon are views of these; none holds the state.

## 10. Presentation and explanation

- **Cues**: at the meaningful points of a use midi raises plain-data cues (source, targets, outcomes, tags) on every
  client. Sounds, Sequencer and Automated Animations are **presenters** of cues.
- **Tags** (49): named facts about a use and its targets (`MidiQOL.tags.get`), fixed at resolution where it matters.
- **Why**: labels and source chips on rolls, `MidiQOL.why(workflow)`, `workflow.trace`, `MidiQOL.useTrace`,
  `MidiQOL.preview(activity, targets)` (what a use would do, nothing rolled or written).
- **Reveal policy** decides what players see (AC, DCs, hit or miss, save results); `tokenNames` hides names.

## 11. Nearer to dnd5e

- midi's behaviour is wrapped onto dnd5e's own activity classes (`use`, `rollAttack`, `rollDamage`, `rollFormula`,
  `getPlacement`); `MidiActivityMixin` is gone. A module's activity type is automated by registering a policy for it.
- Damage is applied through dnd5e's `applyDamage`, and a use's damage is posted as dnd5e damage messages that the use
  card summarises.
- Template placement, attached emanations, transform's form choice and Antimagic Field are dnd5e 6.1's.

## 12. Settings

Settings are declared in a registry and laid out from one table (Overview with profiles, then tabs in setup order),
with a Midi rules tab and player settings. A module declares the midi settings it needs to `settingNeeds`, and the
TroubleShooter lists each one not met with an Auto Fix. Retired settings read their fixed value on load. See
[Settings](https://github.com/tposney/midi-qol/blob/midi-next/docs/Settings-2026-12-08.md).

## 13. Companion modules

midi-next keeps to the engine. Content, the authoring window, world interactions and the HUD are separate modules on
midi's public API, so each is also an example of extending midi:

| Module | Builds on |
|---|---|
| Midi QOL Content (sample items, SRD items, 70 overlays) | rules, overlays, CAT registration |
| Midi QOL Editor (the item view) | the entry editor services, rule formats |
| Midi QOL World (objects, looting, locks, traps, doors) | interactions, `objectTargets`, `searchables`, `itemDrop`, rules on objects |
| Midi QOL DAS HUD | the economy ledger, turn model, hands |
| Readied Actions | deferred uses, `deferredTriggers` |
| Roll Statistics, Encounter Chronicle | `statistics`, `combatRecord`, facts |
| Setup Wizard 2.0 | the settings registry and profiles |

Where CAT and midi do the same thing, only one acts: midi's CAT adapter (`catIntegration.ts`) steps aside for a CAT
feature the GM switched on. What each module supplies: [Companion modules](midi-next-Companion-Modules).

## 14. The contract

- `MidiQOL.apiVersion` (2.0.0) is semver for the plugin API, separate from midi's release version.
- `docs/surface.json` lists everything a module may rely on (counts in section 2), plus the settings and card
  fields. Tests fail when the code and the list disagree.
- A type package (`@midi-qol/types`) carries the provider, step, flow, entry and editor types; `@midi-qol/check`
  checks a module's source against the published names (`npx midi-qol-check src`). Not yet on npm.
- A compatibility line: midi-next can present itself as a chosen 14.7–14.9 release, so 14.x deprecations keep their
  dates. What is going and when: [Deprecations][deprecations].

## 15. Testing

- Pure logic (the step engine, assembly, rules, services' rules) is unit-tested outside Foundry with Vitest; a
  purity test keeps those files free of Foundry.
- Behaviour in a world is tested with Quench, including the order of points and passes against a recorded baseline.
- A use can be run with fixed dice (`workflowOptions.fixedDice`) and a recorded trace (`MidiQOL.useTrace`).

## 16. Reference

On the `midi-next` branch:

- [Steps and reactions](https://github.com/tposney/midi-qol/blob/midi-next/docs/StepsAndReactions-2026-11-19.md)
- [Facts and points][facts]
- [Which mechanism to use][which]
- [From on-use macros to rules](https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md)
- [Rule recipes](https://github.com/tposney/midi-qol/blob/midi-next/docs/RuleRecipes-2026-12-10.md)
- [Deprecations][deprecations]
- [The public surface](https://github.com/tposney/midi-qol/blob/midi-next/docs/surface.json)

[facts]: https://github.com/tposney/midi-qol/blob/midi-next/docs/FactsAndPoints-2026-12-03.md
[which]: https://github.com/tposney/midi-qol/blob/midi-next/docs/WhichMechanism-2026-11-20.md
[deprecations]: https://github.com/tposney/midi-qol/blob/midi-next/docs/Deprecations-2026-12-03.md
