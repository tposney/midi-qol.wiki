# midi-next: architecture

How midi-next is built, for people who write modules or macros against midi. Start: [midi-next](midi-next). How to
use each mechanism: [Extending midi](midi-next-Extending).

## What changed from 14.x

| In 14.x | In midi-next |
|---|---|
| A mechanic (cover, range, flanking, saves, reactions) is midi's code, with particular modules written in | A mechanic is a **service**: midi asks whoever is registered. midi's own answer is one provider among others |
| A use is a state machine inside `Workflow.ts`, steered from hooks | A use is a **flow**: a list of named **steps**, which can be inserted, replaced, wrapped or removed |
| An item's special behaviour is a macro | It is **entries**: data on the item, its activities and its effects |
| Prompts and sockets are each module's own | One **request core** asks players and keeps the deadline; GM actions go over Foundry's queries |
| midi's activity classes replace dnd5e's | midi works on dnd5e's own activity types; a module's type is adopted by a policy |
| A use lives in memory | A use lives on its chat card |

## A use

A use of an activity is a `Workflow`, as before. What it does is a **flow**: an ordered list of **steps**, each
named `midi-qol.<Name>`. The standard flow:

```
NoAction → Start → Transform → PlaceEmanation → AwaitTemplate → TemplatePlaced → AoETargetConfirmation
→ Choices → ValidateRoll → PreambleComplete
→ WaitForUtilityRoll → UtilityRollComplete → RollTable
→ WaitForAttackRoll → AttackRollComplete
→ WaitForDamageRoll → ConfirmRoll → RollConfirmed → DamageRollStarted → DamageRollComplete
→ WaitForSaves → SavesComplete
→ AllRollsComplete → ApplyDynamicEffects → RollFinished → Cleanup → Completed        (Abort, Cancel: any flow)
```

- **Six flows**: `standard`, `savesFirst`, `activeDefence`, `damageOnly`, `damageReroll`, `trap`. Which one a use
  runs is the `useFlow` service's answer.
- **Steps are registered, midi's included.** Their bodies are separate functions, not methods of the workflow.
- **A step returns where the use goes next**: nothing (carry on), another step's id (branch), or
  `midi-qol.Suspend` (wait; resuming runs the step again).
- **Hooks and macro passes belong to the step's name**: `midi-qol.pre<Name>` and `midi-qol.post<Name>`, and the
  same names as onUse passes. They fire whatever code runs the step, so a replaced step keeps its hooks. The 14.x
  hook and pass names are kept.
- **Changes are layered.** A step change can come from one call, one activity, one item, or a module for every use.
  A use's changes are worked out when it starts and stored with it.
- **Reactions are steps** too, run at the point the reaction is asked.

## The chat card is the use

A use's targets, rolls, results, flow, step changes and the step it is waiting in are stored on its chat card.

- A use carries on after a reload, and can be continued on another client.
- A use read back later is the use that ran: `MidiQOL.outcomes(workflow)` gives the same answer in flight and
  rebuilt from the card.
- Targets are `TokenDocument`s throughout.
- A use's targets are its own: it doesn't read or keep the user's targets once it has started.

## Services

A service is a named question midi asks. There are 44.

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
| Areas, objects and interactions | `areaTargets`, `areaTargetRules`, `objectTargets`, `searchables`, `interactionAccess`, `interactionReach`, `interactionTarget`, `itemDrop` (where a dropped item goes: midi unequips it, Midi QOL World puts it on the ground) |
| The shape of a use | `useFlow`, `multiattack`, `forcedMovement`, `deferredTriggers`, `weaponMastery` |
| Presentation and record | `presenters`, `tokenVisuals`, `tokenNames`, `combatRecord` (events only: creature knowledge is midi's own), `statistics` |
| Configuration | `settingNeeds`, `conditions` (runs condition expressions) |
| The entry editor | `entryWording`, `entryTriggers`, `entryOptions`, `entryRecipes`, `entryAutomations` (the editor module adds its own: activity cards, presets and fields) |

Consequences:

- **Integrations are providers.** Cover modules, Monk's TokenBar, Flash Rolls and Epic Rolls are registered
  providers, not special cases in midi's code.
- **midi's optional rules are providers.** Flanking, nearby foe, critical saves, active defence and the rest are
  each a unit registered while its setting is on, and replaceable under the same id.
- **A failing provider is contained.** One that throws is skipped and reported in the TroubleShooter with a count.
- **Everything is attributed.** A contribution carries a label, so the card can say where each part of a roll, each
  source of advantage and each change to damage came from (`MidiQOL.why(workflow)`).

## Events and entries

An **entry** is a piece of an item's behaviour as data: when an event happens, for whom, under a condition, within a
limit, do these actions. Entries live on items, activities and effects, or are supplied for an item by a rule or an
overlay.

- There are **57 events** and **37 actions**. A use's events are raised from its step passes, so an entry acts at a
  known point of the flow. Others are raised by what happens to a creature, by time, and by movement.
- **An action is a contribution to a service or a step change.** A `modifier` action answers `rollModifiers`;
  `damage` is a `damageContributions` contribution. Nothing an entry does bypasses the services, so an entry's
  result is attributed and explained exactly as a module's is.
- `OverTime` effect strings and an activity's Trigger Activity are read as entries and run by the same engine.

The format is on [Item specification](midi-next-Item-Specification).

## Asking people

- **The request core** (`MidiQOL.requests`) asks a user something, with a deadline midi keeps. The first answer
  wins: the player, a GM answering for them, the time-out, or a disconnect.
- **The responses service** gathers everything a creature could do at a point (reactions, bonuses, entries offered,
  a module's offers) into one prompt per player.
- **Holds** stop a use at a point for the GM; **deferred uses** pay now and start when released.
- **GM actions** go through one Foundry query. socketlib is still required, for `MidiQOL.socket()` and modules that
  call it.

## The turn

- **An economy ledger**: actions, bonus actions and reactions spent, refunded and reset in one place; modules add
  kinds.
- **A turn model**: movement budget, what is legal now and the reasons it isn't.
- **Hands**: which weapons are held, and what switching costs.
- **Interactions**: registered things a creature can do to a token or a door.

The hub and Argon are views of these; neither holds the state.

## Presentation

midi raises **cues** at the meaningful points of a use: plain data (source, targets, outcomes, tags), on every
client. Sounds, Sequencer and Automated Animations are presenters of cues.

## Nearer to dnd5e

- midi's behaviour is installed on dnd5e's own activity classes. A module's activity type is automated by
  registering a policy for it.
- Damage is applied through dnd5e's damage application, and a use's damage is posted as dnd5e damage messages.
- Template placement, attached emanations and transform's form choice are dnd5e 6.1's.

## The contract

- `MidiQOL.apiVersion` (`2.0.0`) is semver for the plugin API, separate from midi's release version.
- `docs/surface.json` on the branch lists everything a module may rely on: 254 API names, 124 hooks, 44 services,
  30 steps, 6 flows, 57 entry events, 37 entry actions, 48 tags, 232 flags, the settings. Tests fail when the code
  and the list disagree.
- A type package (`@midi-qol/types`) carries the provider, step, flow, entry and editor types, and `@midi-qol/check`
  checks a module's source against the published names (`npx midi-qol-check src`, for CI). Both are public scoped
  packages, not yet published to npm.
- 14.x deprecations keep their 14.x dates: an internal setting names the 14.x release midi-next stands in for.

## Testing

- Pure logic is unit-tested outside Foundry (Vitest); behaviour in a world is tested with Quench.
- A use can be run with fixed dice (`workflowOptions.fixedDice`) and a recorded trace (`MidiQOL.useTrace`).
- `MidiQOL.preview(activity, targets)` says what a use would do, nothing rolled or written.

## Reference on the branch

- [Steps and reactions](https://github.com/tposney/midi-qol/blob/midi-next/docs/StepsAndReactions-2026-11-19.md)
- [Which mechanism](https://github.com/tposney/midi-qol/blob/midi-next/docs/WhichMechanism-2026-11-20.md)
- [The public surface](https://github.com/tposney/midi-qol/blob/midi-next/docs/surface.json)
