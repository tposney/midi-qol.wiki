# midi-next: rule techniques

Small solutions that come up again and again when writing rules, each with the item it was worked out on. The
[Rules](midi-next-Rules) page explains rules; its worked examples show whole items. This page is the library of pieces:
each entry here has been tried in a running world. Add to it whenever a new item needs a new trick.

## Contents

- [A player's choice, remembered](#a-players-choice-remembered)
- [Ending a concentration spell](#ending-a-concentration-spell)
- [An effect on the target that lasts while the caster concentrates](#an-effect-on-the-target-that-lasts-while-the-caster-concentrates)
- [Reacting to what the caster does, from the target's effect](#reacting-to-what-the-caster-does-from-the-targets-effect)
- [The effect's origin in a condition](#the-effects-origin-in-a-condition)
- [Is this creature the caster's ally?](#is-this-creature-the-casters-ally)
- [Was a target given this spell's effect?](#was-a-target-given-this-spells-effect)
- [Ending the spell when nobody failed the save](#ending-the-spell-when-nobody-failed-the-save)
- [Once per combat](#once-per-combat)
- [Changing the use's save DC](#changing-the-uses-save-dc)
- [A lower critical threshold against one target](#a-lower-critical-threshold-against-one-target)
- [Left at N hit points](#left-at-n-hit-points)
- [Keeping a reaction](#keeping-a-reaction)
- [A bonus to one skill](#a-bonus-to-one-skill)
- [Rerolling only the 1s](#rerolling-only-the-1s)
- [Conditions: what is not available](#conditions-what-is-not-available)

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
  { "type": "effect", "mode": "apply", "what": "<the Compelled effect's id>", "to": "target", "dependsOn": "concentration" }] }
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
use.targets.some(t => !t.actor?.appliedEffects?.some(e => e.name === 'Compelled Duel: Compelled' && e.origin === entry.origin?.uuid))
```

`use.targets` is the use's target tokens. Matching the effect's `origin` as well as its name tells this casting's copy
from another caster's. An enemy only: add `t.disposition * (use.token?.disposition ?? 0) < 0`.

## Ending the spell when nobody failed the save

*Compelled Duel.*

```json
{ "id": "no-duel", "on": "use.end", "if": "!use.workflow?.failedSaves?.size",
  "do": [{ "type": "effect", "mode": "remove", "what": "concentrating", "to": "self" }] }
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
- Not yet possible as a rule: stopping a creature's own movement (Compelled Duel's "can't willingly move more than 30
  feet away"). `moved` tells forced movement apart (`event.forced`), but only after the move.
