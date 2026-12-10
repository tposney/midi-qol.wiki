# midi-next: rule techniques

Small solutions that come up again and again when writing rules, each with the item it was worked out on. The
[Rules](midi-next-Rules) page explains rules; its worked examples show whole items. This page is the library of pieces:
each entry here has been tried in a running world. Add to it whenever a new item needs a new trick.

## Contents

- [Identifiers and ids, never names](#identifiers-and-ids-never-names)
- [A player's choice, remembered](#a-players-choice-remembered)
- [Ending a concentration spell](#ending-a-concentration-spell)
- [An effect on the target that lasts while the caster concentrates](#an-effect-on-the-target-that-lasts-while-the-caster-concentrates)
- [Reacting to what the caster does, from the target's effect](#reacting-to-what-the-caster-does-from-the-targets-effect)
- [The effect's origin in a condition](#the-effects-origin-in-a-condition)
- [Is this creature the caster's ally?](#is-this-creature-the-casters-ally)
- [Was a target given this spell's effect?](#was-a-target-given-this-spells-effect)
- [Ending the spell when nobody failed the save](#ending-the-spell-when-nobody-failed-the-save)
- [Removing a condition as it lands](#removing-a-condition-as-it-lands)
- [Stopping a creature's own move at a distance](#stopping-a-creatures-own-move-at-a-distance)
- [An overlay's rules name its effects](#an-overlays-rules-name-its-effects)
- [Testing an overlay on a new item](#testing-an-overlay-on-a-new-item)
- [Once per combat](#once-per-combat)
- [Changing the use's save DC](#changing-the-uses-save-dc)
- [A lower critical threshold against one target](#a-lower-critical-threshold-against-one-target)
- [Left at N hit points](#left-at-n-hit-points)
- [Keeping a reaction](#keeping-a-reaction)
- [A bonus to one skill](#a-bonus-to-one-skill)
- [Rerolling only the 1s](#rerolling-only-the-1s)
- [Conditions: what is not available](#conditions-what-is-not-available)

## Identifiers and ids, never names

Names change with the world's language (Babele translates items and their effects) and with whoever edited the item.
A rule that compares names quietly stops working. Name things the way that doesn't change:

| To name | Use | Example |
|---|---|---|
| an item | its `system.identifier` | `use.item?.system?.identifier === 'magic-missile'` |
| one of the rule's own item's effects | its id (`what`, `dependsOn`) | `"what": "mqeCdCompelled00"` |
| a base item's effect (an overlay's, a feat's) | its id in dnd5e's or the PHB's pack (the same id in both) | `"what": "B0d2x2p98X9D3vRh"` (Sentinel's Halted) |
| a condition | its status id | `"what": "prone"`, `actor.statuses.has('prone')` |
| an effect a creature has | `hasEffect(creature, ref)` | below |

`hasEffect(creature, ref)` (a token, an actor, or a condition's `target` / `source` / `self`) is true when the creature
has an effect that came from an item, read from what dnd5e, DAE and midi record on the copy, not from its name:

- `hasEffect(self.actor, 'bladesong')`: an effect from the item whose identifier is `bladesong`.
- `hasEffect(t, { effect: '<effect id>' })`: a copy of that item effect (or the effect itself).
- `hasEffect(t, { effect: '<effect id>', origin: entry.origin.uuid })`: this casting's copy, not another caster's.
- `{ item, effect, origin }` combine: every one given must match.

## A player's choice, remembered

*Agonizing Blast: which cantrips it improves.*

Declare a setting on the item (`flags.midi-qol.configSpec`); the owner picks it in the item's rules form, under
**Settings**, and it is kept on the item (`flags.midi-qol.config`) until changed. Every rule of the item, its activities
and its effects wherever applied reads it as `config.<key>`.

```json
"configSpec": [{ "key": "cantrips", "label": "Cantrips it improves", "type": "select", "multiple": true,
                 "options": { "items": "type === 'spell' && system.level === 0" } }]
```
```json
{ "id": "agonizing-blast", "on": "use.damageRolled", "who": { "is": "self" },
  "if": "[config.cantrips ?? []].flat().includes(use.item?.system?.identifier)",
  "do": [{ "type": "bonus", "kind": "add", "formula": "@abilities.cha.mod" }] }
```

- Options: a list (`[{ "value", "label" }]`), the owner's items by a condition (`{ "items": "..." }`), or a named list
  (`{ "list": "creatureTypes" }`).
- `[x].flat()` reads a setting the same whether one value or several were chosen.

## Ending a concentration spell

*Compelled Duel, Dispel Evil and Good.*

Remove the `concentrating` status: dnd5e ends the concentration and everything that depends on it.

```json
{ "type": "effect", "mode": "remove", "what": "concentrating", "to": "self" }
```

From an effect on someone else, `"to": "origin"` ends the caster's.

## An effect on the target that lasts while the caster concentrates

*Compelled Duel.*

```json
{ "id": "duel", "on": "use.target.saveFailed", "do": [
  { "type": "effect", "mode": "apply", "what": "<the Dueling effect's id>", "to": "self", "dependsOn": "concentration" },
  { "type": "effect", "mode": "apply", "what": "mqeCdCompelled00", "to": "target", "dependsOn": "concentration" }] }
```

`dependsOn: "concentration"` makes the copy depend on the caster's concentration on this item, whoever it is applied
to. Without that concentration the effect is not applied (and a warning says so).

## Reacting to what the caster does, from the target's effect

*Compelled Duel.*

- The caster's turn: `originTurnStart` / `originTurnEnd` on the target's effect.
- Anything else the caster does (`attacks`, `casts`, `dealsDamage`): put the rule on an effect on the caster (apply one
  `to: "self"` alongside the target's) and listen there. `who: origin` is only collected for the origin's turn events.

```json
{ "id": "far", "on": "originTurnEnd", "if": "getDistance(origin.actor?.uuid, self?.uuid) > 30",
  "do": [{ "type": "effect", "mode": "remove", "what": "concentrating", "to": "origin" }] }
```

## The effect's origin in a condition

*Compelled Duel, Hex, Sanctuary.*

In an effect's rule two names look alike:

| Name | What it is |
|---|---|
| `origin` | the creature whose use applied the effect: `origin.actor` |
| `entry.origin` | the effect's origin: `entry.origin.uuid` (the effect's `origin` string), `.item`, `.activity`, `.spellLevel`, `.dc` |

`origin.uuid` is undefined, and a comparison with it quietly fails: use `entry.origin.uuid`.

## Is this creature the caster's ally?

*Compelled Duel: an ally of the caster damages the target.*

```
!!use && use.actor?.uuid !== origin.actor?.uuid && use.token?.disposition === origin.actor?.prototypeToken?.disposition
```

At `damaged`, `use` is the use that dealt the damage. Damage without a use (a dnd5e damage card) has no `use`, so it is
never counted as an ally's.

## Was a target given this spell's effect?

*Compelled Duel: the caster attacks a creature other than the duelled one.*

```
use.targets.some(t => !hasEffect(t, { effect: 'mqeCdCompelled00', origin: entry.origin?.uuid }))
```

`use.targets` is the use's target tokens. Matching the copy's `origin` as well as its source effect tells this casting's
copy from another caster's. An enemy only: add `t.disposition * (use.token?.disposition ?? 0) < 0`.

## Ending the spell when nobody failed the save

*Compelled Duel.*

```json
{ "id": "no-duel", "on": "use.end", "if": "!use.workflow?.failedSaves?.size",
  "do": [{ "type": "effect", "mode": "remove", "what": "concentrating", "to": "self" }] }
```

## Removing a condition as it lands

*Resolute Legacy: the first Frightened from a chosen creature type.*

`gainsCondition` fires after the condition is applied (it can't cancel it), for the effect that brought it, and only
when the creature didn't already have it, so removing it there takes off just the new one. `end` then ends the
protection holding the rule. The creature type is a setting (`{ "list": "creatureTypes" }`).

```json
{ "id": "resolute", "on": "gainsCondition",
  "if": "event.status === 'frightened' && !!config.creatureType && (fromUuidSync(event.effect?.origin ?? '')?.actor ?? fromUuidSync(event.effect?.origin ?? ''))?.system?.details?.type?.value === config.creatureType",
  "do": [{ "type": "effect", "mode": "remove", "what": "frightened", "to": "self" }, { "type": "end" }] }
```

`event.effect.origin` is the item that frightened it; `fromUuidSync(...).actor` its creature.

## Stopping a creature's own move at a distance

*Compelled Duel: the target can't willingly move more than 30 feet away from the caster.*

A rule on the creature's effect watches a distance from its origin. When the creature's own move crosses it, the move
is split at the last space within it and the rule runs there; `abort` ends the move.

```json
{ "id": "leash", "on": "leavesDistance", "distance": { "within": 30, "of": "origin" }, "do": [{ "type": "abort" }] }
```

- Forced movement and teleports are not checked.
- Already beyond the distance (pushed there), a step farther away is stopped; moving closer is allowed.
- Every space of the path counts: a route out past the distance and back is stopped at the edge.
- `entersDistance` is the other direction (raised at the first space within it). `event.within` and
  `event.creatureToken` (the anchor) are in the rule's condition data.

## An overlay's rules name its effects by id

*Compelled Duel's, Sentinel's and Haste's overlays.*

An overlay's effects are added to the item it overlays with their own ids, so an `effect` action in the overlay names
them by id (`"what": "mqeCdCompelled00"`). The overlaid item's own effects keep the ids of the pack it was
taken from (dnd5e's SRD and the PHB share them): Haste's overlay names dnd5e's Lethargy as `S5XcFawnnNHO8bUr`. An
overlay effect that adds rules to one of the base item's effects carries that effect's id. `what` and `dependsOn` take
ids and status ids only: a name is not looked up.

## Testing an overlay on a new item

The overlay's effects are added to an item shortly after it is created. A test that creates the item and uses it at
once finds them missing; wait for them first:

```js
await waitFor(() => item.effects.has("mqeCdCompelled00"), 5000);
```

## Once per combat

```json
"limit": { "per": "combat" }
```

Outside combat the count runs until the next combat starts.

## Changing the use's save DC

*Profane Blessing: +2 to necromancy spells.*

```json
{ "on": "use.configure", "who": { "is": "self" }, "if": "tags.use.kind === 'spell' && tags.use.school === 'nec'",
  "do": [{ "type": "change", "saveDC": "+2" }] }
```

## A lower critical threshold against one target

*Undaunted Warrior: 19 against monstrosities.*

```json
{ "on": "use.targeted", "who": { "is": "self" }, "if": "isA(target, 'monstrosity')",
  "do": [{ "type": "modifier", "mode": "criticalThreshold", "value": 19 }] }
```

## Left at N hit points

*Undeathly Fortitude, Ember Blaze.*

```json
{ "on": "damaging", "who": { "is": "self" }, "if": "attributes.hp.value > 0",
  "do": [{ "type": "damageChange", "stage": "complete", "keepAt": 1 }] }
```

## Keeping a reaction

*Focused Reactivity: a check, and on a success the reaction isn't spent.*

```json
{ "on": "spendingReaction", "who": { "is": "self" },
  "do": [{ "type": "check", "activity": "<check activity id>", "then": [{ "type": "abort" }] }] }
```

## A bonus to one skill

*Arcturian Training.*

Checks, saves and skills take bonuses at `roll.preResult` (an `add` at `roll.preRoll` reaches only attacks);
`event.skill` / `event.ability` say what is rolled.

```json
{ "on": "roll.preResult", "who": { "is": "self" }, "if": "event.skill === 'ath'",
  "do": [{ "type": "bonus", "kind": "add", "formula": "@prof", "rolls": "skill" }] }
```

## Rerolling only the 1s

*Abyssal Resistance: death saves.*

```json
{ "on": "roll.preResult", "who": { "is": "self" },
  "do": [{ "type": "bonus", "kind": "reroll", "dice": "ones", "keep": "new", "rolls": "death" }] }
```

Not offered when no die shows a 1. `roll.postResult` is only asked after a known failure; use `roll.preResult` for a
reroll that should always be considered.

## Conditions: what is not available

- `Object` and other globals aren't in the condition sandbox: `Object.values(...)` fails (the rule warns and does
  nothing). Read what you need from `use`, `target`, `event` and the helpers.
- Array and string methods such as `flat`, `map`, `some`, `join`, `split` are allowed; methods that change an array
  (`push`, `sort`, `splice`) are not.
- `moved` comes after a move (`event.forced` tells forced movement apart); to stop a move, use `leavesDistance`.
