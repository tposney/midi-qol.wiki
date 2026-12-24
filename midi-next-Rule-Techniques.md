# midi-next: rule techniques

Small solutions that come up again and again when writing rules, most with the item they were worked out on. The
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
- [An overlay's rules name its effects by id](#an-overlays-rules-name-its-effects-by-id)
- [Testing an overlay on a new item](#testing-an-overlay-on-a-new-item)
- [Once per combat](#once-per-combat)
- [Changing the use's save DC](#changing-the-uses-save-dc)
- [A lower critical threshold against one target](#a-lower-critical-threshold-against-one-target)
- [Left at N hit points](#left-at-n-hit-points)
- [Keeping a reaction](#keeping-a-reaction)
- [A bonus to one skill](#a-bonus-to-one-skill)
- [Rerolling only the 1s](#rerolling-only-the-1s)
- [Offering a spell on the owner's melee hit](#offering-a-spell-on-the-owners-melee-hit)
- [Damage added to the whole use](#damage-added-to-the-whole-use)
- [A triggered use's damage doubled by the hit's critical](#a-triggered-uses-damage-doubled-by-the-hits-critical)
- [Damage on a miss](#damage-on-a-miss)
- [What a triggered use knows of the use that started it](#what-a-triggered-use-knows-of-the-use-that-started-it)
- [Several attacks from one count](#several-attacks-from-one-count)
- [A burst around the target](#a-burst-around-the-target)
- [A later use at the level first cast, only while the spell lasts](#a-later-use-at-the-level-first-cast-only-while-the-spell-lasts)
- [Healing from damage dealt](#healing-from-damage-dealt)
- [Lowering maximum hit points by the damage taken](#lowering-maximum-hit-points-by-the-damage-taken)
- [A total kept for later in the use](#a-total-kept-for-later-in-the-use)
- [Changing the damage type after the roll](#changing-the-damage-type-after-the-roll)
- [Once a turn, for a resource](#once-a-turn-for-a-resource)
- [Granting attacks](#granting-attacks)
- [Limiting or raising actions and attacks](#limiting-or-raising-actions-and-attacks)
- [An action or a Bonus Action, not both](#an-action-or-a-bonus-action-not-both)
- [A target drops what it holds](#a-target-drops-what-it-holds)
- [An effect until a creature's next turn](#an-effect-until-a-creatures-next-turn)
- [Rolling a die and acting on it](#rolling-a-die-and-acting-on-it)
- [A distance chosen as the rule runs](#a-distance-chosen-as-the-rule-runs)
- [Only creatures that can see the area](#only-creatures-that-can-see-the-area)
- [Ended by damage, or by a neighbour's action](#ended-by-damage-or-by-a-neighbours-action)
- [Extra damage when the caster harms the bearer](#extra-damage-when-the-caster-harms-the-bearer)
- [Healing each turn that fire or acid stops](#healing-each-turn-that-fire-or-acid-stops)
- [Setting a stored field](#setting-a-stored-field)
- [Rules on a summoned creature](#rules-on-a-summoned-creature)
- [One overlay for many creatures: role effects and creature settings](#one-overlay-for-many-creatures-role-effects-and-creature-settings)
- [Light or darkness over an area](#light-or-darkness-over-an-area)
- [Conditions: what is not available](#conditions-what-is-not-available)

The examples from *MidiQOL SRD Items*, *MidiQOL Sample Items* and *MidiQOL Overlays* are in
[Midi QOL Content](https://github.com/tposney/midi-qol-content); open the item named to see the whole of it.

## Identifiers and ids, never names

Names change with the world's language (Babele translates items and their effects) and with whoever edited the item.
A rule that compares names quietly stops working. Name things the way that doesn't change:

| To name | Use | Example |
|---|---|---|
| an item | its `system.identifier` | `use.item?.system?.identifier === 'magic-missile'` |
| one of the rule's own item's effects | its id (`what`, `dependsOn`) | `what: "mqeCdCompelled00"` |
| your own item's effect, in a rule you write by hand | its name works too (`what` is tried as an id first); it breaks if the effect is renamed or translated | `what: "Hobbled"` |
| a base item's effect (an overlay's, a feat's) | its id in dnd5e's or the PHB's pack (the same id in both) | `what: "B0d2x2p98X9D3vRh"` (Sentinel's Halted) |
| a condition | its status id | `what: "prone"`, `actor.statuses.has('prone')` |
| an effect a creature has | `hasEffect(creature, ref)` | below |

`hasEffect(creature, ref)` (a token, an actor, or a condition's `target` / `source` / `self`) is true when the creature
has an effect that came from an item, read from what dnd5e, DAE and midi record on the copy, not from its name:

- `hasEffect(self.actor, 'bladesong')`: an effect from the item whose identifier is `bladesong`.
- `hasEffect(t, { effect: '<effect id>' })`: a copy of that item effect (or the effect itself).
- `hasEffect(t, { effect: '<effect id>', origin: effect.origin })`: this casting's copy, not another caster's.
- `{ item, effect, origin }` combine: every one given must match.

## A player's choice, remembered

*Agonizing Blast: which cantrips it improves.*

Declare a setting on the item (`flags.midi-qol.configSpec`); the owner picks it in the item's rules form, under
**Settings**, and it is kept on the item (`flags.midi-qol.config`) until changed. Every rule of the item, its activities
and its effects wherever applied reads it as `config.<key>`.

```js
configSpec: [{ key: "cantrips", label: "Cantrips it improves", type: "select", multiple: true,
                 options: { items: "type === 'spell' && system.level === 0" } }]
```
```js
{
  id: "agonizing-blast",
  on: "use.damageRolled",
  who: { is: "self" },
  if: "[config.cantrips ?? []].flat().includes(use.item?.system?.identifier)",
  do: [{ type: "bonus", kind: "add", formula: "@self.abilities.cha.mod" }]
}
```

- Options: a list (`[{ "value", "label" }]`), the owner's items by a condition (`{ items: "..." }`), or a named list
  (`{ list: "creatureTypes" }`).
- `[x].flat()` reads a setting the same whether one value or several were chosen.

## A setting that names one of the item's parts

*The same rules on items whose activities and effects have different ids.*

A setting of type `activity` or `effect` offers the item's own activities or effects; a rule names the chosen one as
`"@config.<key>"` wherever it would give an id.

```js
configSpec: [
  { key: "save", label: "The save", type: "activity", filter: "type === 'save'" },
  { key: "held", label: "What a failed save gives", type: "effect", filter: "appliedBy.includes(config.save)" }
]
```
```js
{
  id: "follow-up",
  on: "use.target.hit",
  do: [{ type: "use", activity: "@config.save", to: "target" }]
}
```

- `filter` is a condition tried on each part; without one every activity or effect is offered. An activity is `id`,
  `type`, `name`, `identifier`, `abilities` (its save or check abilities) and `effects` (the ids of the effects it
  applies); an effect is `id`, `name`, `statuses`, `transfer`, `enchantment` and `appliedBy` (the ids of the activities
  that apply it).
- `config` in a filter is the item's settings, so one setting narrows another: above, only the effects the chosen save
  applies are offered.
- `"@config.<key>"` is read where a rule names an activity (a `use` action's, or the rule's own `activity`), an effect
  (`effect` actions' `what` and `dependsOn`, an `enchant` action's `profile`) or a status (`what`); a setting holding
  several values gives them all to `what`.

## A setting or a choice as any value of an action

*One rule whose damage type, ability or mode the item's owner sets.*

Any field of an action may give `"@config.<key>"` (a setting of the item) or `"@choices.<rule id>"` (what a rule's
choice picked) in place of its value. The action runs with the value itself.

```js
configSpec: [
  { key: "formula", label: "Damage", type: "text", default: "1d6" },
  { key: "type", label: "Damage type", type: "select", options: { list: "damageTypes" }, default: "necrotic" }
]
```
```js
{ id: "extra", on: "hit", do: [{ type: "damage", formula: "@config.formula", damageType: "@config.type", to: "target" }] }
```

- **A list's item** may name one too, and takes its value or values: `ability: ["@config.abilities", "con"]`.
- **Nothing set or chosen**: the field is left out, as if the action did not give it.
- **A formula field** takes the value as its formula, so a setting may hold one (`"@origin.dc"`). Inside a longer
  formula (`"1d6 + @config.bonus"`) the setting is read from the rule's data, as every `@name` in a rule's formula.
- **Not read this way**: an action's `type`, `if` and `on`, and a rule's own fields (`on`, `who`). A condition reads
  settings as `config.<key>` and choices as `choices.<id>`.
- **A second save only if the first fails**: the first `use` action's `ifFailed` (its `ifSaved` when the target saves). At one of
  the use's own events the follow-up runs when the use completes, and its branch after it:

```js
do: [{ type: "use", activity: "@config.first", to: "target",
       ifFailed: [{ type: "use", activity: "@config.second", to: "target" }] }]
```

- **The same rules twice on one item**: give each set's settings a `scope` and its rules the same `settings`. A scoped
  setting is kept at `flags.midi-qol.config.<scope>.<key>`; a rule with `settings: "<scope>"` reads that scope's values
  as `config.<key>` and `"@config.<key>"`, over the item's own of the same key. Other rules read them as
  `config.<scope>.<key>`.

```js
configSpec: [
  { key: "strike", scope: "first", label: "First strike", type: "activity" },
  { key: "strike", scope: "second", label: "Second strike", type: "activity" }
]
// two rules, the same but for their id and scope
{ id: "first-strike", settings: "first", on: "use.target.each", do: [{ type: "use", activity: "@config.strike", to: "target" }] }
{ id: "second-strike", settings: "second", on: "use.target.each", do: [{ type: "use", activity: "@config.strike", to: "target" }] }
```

## Ending a concentration spell

*Compelled Duel, Dispel Evil and Good.*

Remove the `concentrating` status: dnd5e ends the concentration and everything that depends on it.

```js
{ type: "effect", mode: "remove", what: "concentrating", to: "self" }
```

From an effect on someone else, `to: "origin"` ends the caster's.

## An effect on the target that lasts while the caster concentrates

*Compelled Duel.*

```js
{
  id: "duel",
  on: "use.target.saveFailed",
  do: [
    {
      type: "effect",
      mode: "apply",
      what: "<the Dueling effect's id>",
      to: "self",
      dependsOn: "concentration"
    },
    { type: "effect", mode: "apply", what: "mqeCdCompelled00", to: "target", dependsOn: "concentration" }
  ]
}
```

`dependsOn: "concentration"` makes the copy depend on the caster's concentration on this item, whoever it is applied
to. Without that concentration the effect is not applied (and a warning says so).

## Reacting to what the caster does, from the target's effect

*Compelled Duel.*

- The caster's turn: `originTurnStart` / `originTurnEnd` on the target's effect.
- Anything else the caster does (`attacks`, `casts`, `dealsDamage`): put the rule on an effect on the caster (apply one
  `to: "self"` alongside the target's) and listen there. `who: origin` is only collected for the origin's turn events.

```js
{
  id: "far",
  on: "originTurnEnd",
  if: "getDistance(origin.actor?.uuid, self?.uuid) > 30",
  do: [{ type: "effect", mode: "remove", what: "concentrating", to: "origin" }]
}
```

## The effect's origin in a condition

*Compelled Duel, Hex, Sanctuary.*

In an effect's rule two names look alike:

| Name | What it is |
|---|---|
| `origin` | the creature whose use applied the effect: `origin.actor` |
| `origin` | whoever applied the rule's effect, and that use: `origin.item`, `.activity`, `.spellLevel`, `.dc`; the effect's own `origin` string (what applied it, by uuid) is `effect.origin` |

`origin.uuid` is the origin creature's token uuid, not what applied the effect: compare an effect's origin with `effect.origin`.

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
use.targets.some(t => !hasEffect(t, { effect: 'mqeCdCompelled00', origin: effect.origin }))
```

`use.targets` is the use's target tokens. Matching the copy's `origin` as well as its source effect tells this casting's
copy from another caster's. An enemy only: add `t.disposition * (use.token?.disposition ?? 0) < 0`.

## Ending the spell when nobody failed the save

*Compelled Duel.*

```js
{
  id: "no-duel",
  on: "use.end",
  if: "!workflow?.failedSaves?.size",
  do: [{ type: "effect", mode: "remove", what: "concentrating", to: "self" }]
}
```

## Removing a condition as it lands

*A protection against the first Frightened from a chosen creature type.*

`gainsCondition` fires after the condition is applied (it can't cancel it), for the effect that brought it, and only
when the creature didn't already have it, so removing it there takes off just the new one. `end` then ends the
protection holding the rule. The creature type is a setting (`{ list: "creatureTypes" }`).

```js
{
  id: "resolute",
  on: "gainsCondition",
  if: "event.status === 'frightened' && !!config.creatureType && isA(source, config.creatureType)",
  do: [{ type: "effect", mode: "remove", what: "frightened", to: "self" }, { type: "end" }]
}
```

At `gainsCondition`, `source` is the creature that frightened it (the actor of the item, activity or enchantment the
effect came from) and `target` the creature gaining it; `isA` matches its type, subtypes and species: Protection from
Evil and Good (*MidiQOL SRD Items*) checks several types with `isA(source, ['aberration', 'celestial', ...])`. Its type
alone is `source.details.type.value`. Not `source.raceOrType` for a type: it gives a species name ahead of the type.

## Stopping a creature's own move at a distance

*Compelled Duel: the target can't willingly move more than 30 feet away from the caster.*

A rule on the creature's effect watches a distance from its origin. When the creature's own move crosses it, the move
is split at the last space within it and the rule runs there; `abort` ends the move.

```js
{ id: "leash", on: "leavesDistance", distance: { within: 30, of: "origin" }, do: [{ type: "abort" }] }
```

- Forced movement and teleports are not checked.
- Already beyond the distance (pushed there), a step farther away is stopped; moving closer is allowed.
- Every space of the path counts: a route out past the distance and back is stopped at the edge.
- `entersDistance` is the other direction (raised at the first space within it). `event.within` is in the rule's
  condition data; the mover is `source` and the anchor (the creature the distance is measured from) is `target`.

## An overlay's rules name its effects by id

*Compelled Duel's, Sentinel's and Haste's overlays.*

An overlay's effects are added to the item it overlays with their own ids, so an `effect` action in the overlay names
them by id (`what: "mqeCdCompelled00"`). The overlaid item's own effects keep the ids of the pack it was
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

```js
limit: { per: "combat" }
```

Outside combat the count runs until the next combat starts.

## Changing the use's save DC

*+2 to the save DC of necromancy spells.*

```js
{
  on: "use.configure",
  who: { is: "self" },
  if: "tags.use.kind === 'spell' && tags.use.school === 'nec'",
  do: [{ type: "change", saveDC: "+2" }]
}
```

## A lower critical threshold against one target

*A critical hit on 19 or 20 against monstrosities.*

```js
{
  on: "use.targeted",
  who: { is: "self" },
  if: "isA(target, 'monstrosity')",
  do: [{ type: "modifier", mode: "criticalThreshold", value: 19 }]
}
```

## Left at N hit points

*Damage that would drop the creature to 0 leaves it at 1 instead.*

```js
{
  on: "damaging",
  who: { is: "self" },
  if: "self.attributes.hp.value > 0",
  do: [{ type: "damageChange", stage: "complete", keepAt: 1 }]
}
```

## Keeping a reaction

*An activity's check, and on a success the reaction isn't spent.*

```js
{
  on: "spendingReaction",
  who: { is: "self" },
  do: [{ type: "use", activity: "<check activity id>", ifPassed: [{ type: "abort" }] }]
}
```

`use` rolls the activity's own check at once, nothing consumed; for a check against a DC of the rule's own, use
`{ type: "check", ability, dc }`.

## A bonus to one skill

*Proficiency bonus added to Athletics checks.*

Checks, saves and skills take bonuses at `roll.preResult` (an `add` at `roll.preRoll` reaches only attacks);
`event.skill` / `event.ability` say what is rolled.

```js
{
  on: "roll.preResult",
  who: { is: "self" },
  if: "event.skill === 'ath'",
  do: [{ type: "bonus", kind: "add", formula: "@self.prof", rolls: "skill" }]
}
```

## Rerolling only the 1s

*Rerolling 1s on death saves.*

```js
{
  on: "roll.preResult",
  who: { is: "self" },
  do: [{ type: "bonus", kind: "reroll", dice: "ones", keep: "new", rolls: "death" }]
}
```

Not offered when no die shows a 1. `roll.postResult` is only asked after a known failure; use `roll.preResult` for a
reroll that should always be considered.

## Offering a spell on the owner's melee hit

*Divine Smite, Searing Smite (SRD Items, Spells › 1st Level).*

An item rule that hears its owner's uses (`who: self`) at each target, offered when the attack hit with a melee weapon,
once a turn. Its action uses the spell's own activity: a triggered use, so it counts as a cast, spends the slot
(dnd5e's dialog, `configure: true`) and the Bonus Action, and inherits the hit's critical.

```js
{
  id: "smite",
  on: "use.target.each",
  who: { is: "self" },
  offer: "ask",
  limit: { per: "turn" },
  label: "Divine Smite",
  if: "!!outcome?.attack?.hit && tags.use.attack === 'mwak'",
  do: [{ type: "use", activity: "dnd5eactivity200", to: "target", consume: true, configure: true }]
}
```

## Damage added to the whole use

*Divine Smite's extra die against a Fiend or Undead.*

At a use-wide event (`use.damageRoll`) a `damage` action goes to the use's targets: leave `to` out, or write
`to: "targets"`. `to: "target"` names nobody there, because the event is about no one target. The condition reads
`use.targets`.

```js
{
  id: "unholy",
  on: "use.damageRoll",
  label: "Divine Smite: Fiend or Undead",
  if: "use.targets.some(t => isA(t.actor, 'fiend', 'undead'))",
  do: [{ type: "damage", formula: "1d8", damageType: "radiant", label: "Divine Smite: Fiend or Undead" }]
}
```

## A triggered use's damage doubled by the hit's critical

*Searing Smite, Shining Smite.*

The triggered use inherits the critical, but dnd5e's data must allow it: the activity's `damage.critical.allow: true`.
dnd5e ships some smites with it off; the SRD Items copies have it on.

## Damage on a miss

*The MidiQOL Recipes pack's "Damage on a miss"; Weapon Mastery's Graze.*

Use an activity on the target that was missed:

```js
{
  id: "splash",
  on: "use.target.missed",
  do: [{ type: "use", activity: "<the damage activity>", to: "target", consume: false, configure: false }]
}
```

- The damage is a real activity: its dice, type and scaling are set on dnd5e's sheet, and the player sees its roll.
- Leave its damage part with no type and it deals the type of the attack that missed
  ([what a triggered use knows](#what-a-triggered-use-knows-of-the-use-that-started-it)).
- Not a `damage` action at `use.missed` or `use.target.missed`: damage there joins the use's damage roll, which is
  not rolled when everything missed and is applied only to the targets that were hit. A `damage` action does work at
  the end of the use, `on: "use.end"` with `to: "missedTargets"`, or as Acid Arrow has it (SRD Items, Spells ›
  2nd Level), `on: "use.target.each"` with `if: "!!outcome?.attack && !outcome.attack.hit"`; it shows a total, not a roll.

## What a triggered use knows of the use that started it

*Weapon Mastery's Graze (ability modifier damage of the weapon's type); the smites.*

An activity used by a rule's `use` action at a use event, or by an activity's Trigger Activity setting, is prepared
with the triggering use's facts. Its own formulas read them as `@trigger.<name>`: `@trigger.mod` (the modifier of
the ability the triggering use attacked with), `@trigger.damageType`, `@trigger.attack.total`,
`@trigger.attack.critical`, `@trigger.item.name` and the rest
([the full list](midi-next-Action-Reference#use)).

```js
// The used activity's damage part, on dnd5e's sheet: a custom formula and no damage type
{ custom: { enabled: true, formula: "@trigger.mod" }, types: [] }
```

- **No damage type on a part**: it deals the triggering use's first damage type. This is how one "on a miss" or
  "extra blow" activity serves a slashing sword and a fire bolt alike.
- **Only the first type** is passed on: an attack dealing slashing and fire passes slashing.
- **Where it is read**: `@trigger` is part of the used activity's roll data, so it is read by that activity's own
  formulas (its damage, its save DC).
- **Not where `use` runs at once** (a turn's start, a death): there is no triggering use.

## Several attacks from one count

*Eldritch Blast (SRD Items, Cantrips).*

An attack activity with `strikes: true`: its target count is the number of attacks (Eldritch Blast's beams). Each
strike is its own use with its own card. With one target it takes them all; otherwise the owner shares them among the
targets (and any other creature in range), and is asked again when a struck creature drops. The cast's card shows a
creature as hit if any strike hit it.

## A burst around the target

*Ice Knife (SRD Items, Spells › 1st Level).*

```js
{
  id: "burst",
  on: "use.completed",
  do: [
    {
      type: "use",
      activity: "dnd5eactivity100",
      to: "near",
      near: { within: 5, of: "target", withTarget: true, max: "all" },
      consume: false,
      configure: false
    }
  ]
}
```

`of: "target"` counts the target whether it was hit or missed; `withTarget` includes it; `max: "all"` takes every
creature in range.

## A later use at the level first cast, only while the spell lasts

*Vampiric Touch's Touch Again (SRD Items, Spells › 3rd Level).*

The cast applies a self effect (`flags.dae.selfTarget` and `selfTargetAlways`; it ends with the spell's concentration
and records the cast level). A rule on that effect sets the later activity's level:

```js
{
  id: "cast-level",
  on: "use.configure",
  if: "use.activity?.id === 'mqsVampTouchAgn0'",
  do: [{ type: "change", spellLevel: "@origin.spellLevel" }]
}
```

and the later activity refuses to run without it:

```js
{
  id: "lasting",
  on: "use.configure",
  if: "!hasEffect(self, { effect: 'mqsVampiricTouch' })",
  do: [{ type: "abort", reason: "Vampiric Touch has ended" }]
}
```

- `self` is the rule's owner; `actor` is not a name in a rule (the Actor is `self.actor`), so `hasEffect(actor, ...)`
  finds nothing.
- Give the later activity its own duration (`duration.override: true`, `units: "inst"`, `concentration: false`).
  Otherwise it uses the spell's, concentration included, and starting that concentration again ends the first casting.

## Healing from damage dealt

*Vampiric Touch.*

```js
{
  id: "drain",
  on: "use.target.each",
  if: "!!outcome?.attack?.hit",
  do: [{ type: "heal", formula: "floor(@taken.necrotic / 2)", healingType: "healing", to: "self" }]
}
```

`@taken.<type>` is what the target took, after resistances. Roll formulas can't hold JavaScript:
`floor((@taken.necrotic ?? 0) / 2)` fails as a whole and the action does nothing. Conditions (`if`) can.

## Lowering maximum hit points by the damage taken

*Life Drain (Sample Items, Features › Monster Features: Specter, Wight, Wraith).*

```js
{
  id: "life-drain",
  on: "use.target.each",
  if: "[\"ZCPz7voSLon5Bg5E\"].includes(use.activity?.id) && (taken?.necrotic ?? 0) > 0",
  do: [
    { type: "damage", damageType: "maximum", formula: "@taken.necrotic", to: "target", label: "Life Drain" }
  ]
}
```

Damage of type `maximum` lowers the hit point maximum; the card notes what each creature lost under the label.

## A total kept for later in the use

*Gloves of Soul Catching (Sample Items, Items › Wondrous Items).*

A `damage` action's `as` keeps its rolled total (critical dice included) for the use's later rules as `@rolls.<as>`.
Here the wearer's choice, made on the hit, decides at the use's end what the total is used for:

```js
[
  {
    id: "soul-catching",
    on: "use.hit",
    who: { is: "self" },
    if: "use.item?.system.identifier === 'unarmed-strike'",
    choose: {
      kind: "option",
      options: [
        { value: "heal", label: "Regain hit points" },
        { value: "advantage", label: "Advantage on your next roll" }
      ]
    },
    do: [{ type: "damage", formula: "2d10", damageType: "force", as: "soulCatching" }]
  },
  {
    id: "soul-catching-benefit",
    on: "use.end",
    who: { is: "self" },
    do: [
      { type: "heal", formula: "@rolls.soulCatching", to: "self", if: "choices['soul-catching'] === 'heal'" },
      {
        type: "effect",
        mode: "apply",
        what: "glovesSoulCatAdv",
        to: "self",
        if: "choices['soul-catching'] === 'advantage'"
      }
    ]
  }
]
```

A rule id with a hyphen is read as `choices['soul-catching']`; the sentence views read that form. Added damage with
no type of its own takes the use's, so a change of the use's type after the roll changes it too (the Elemental gloves'
2d10 with Elemental Strike).

## Changing the damage type after the roll

*Empowered Strikes (Overlays, Classes › Monk); Shillelagh (Sample Items, Cantrips).*

Ask on the hit, change at `use.damageRolled`. The asking rule has no actions of its own:

```js
[
  {
    id: "empowered-strikes",
    on: "use.hit",
    who: { is: "self" },
    if: "w.item?.system?.identifier === 'unarmed-strike'",
    choose: { kind: "damageType", options: [{ value: "normal", label: "Its normal type" }, "force"] },
    do: []
  },
  {
    id: "empowered-strikes-type",
    on: "use.damageRolled",
    who: { is: "self" },
    if: "w.item?.system?.identifier === 'unarmed-strike' && choices['empowered-strikes'] === 'force'",
    do: [{ type: "change", retype: { to: "force" } }]
  }
]
```

## Once a turn, for a resource

*Stunning Strike (Overlays, Classes › Monk).*

```js
{
  id: "stunning-strike",
  on: "use.target.each",
  who: { is: "self" },
  offer: "ask",
  limit: { per: "turn" },
  cost: { amount: 1, from: ["monks-focus"], label: "Focus Points" },
  if: "!!outcome?.attack?.hit && (use.item?.system?.identifier === 'unarmed-strike' || ...)",
  do: [{ type: "use", activity: "Xto99a8Zt46VLwaR", to: "target", consume: false, configure: false }]
}
```

`cost.from` names the identifiers of the items whose uses pay; the offer shows only while they have enough left. On a
successful save, a rule on the save activity (`use.target.each`, `if: "!!outcome?.save?.success"`) applies Slowed and an
Off Guard effect whose rule (`on: "attacked"`, a `bonus` of mode advantage, then `end`) gives the next attack
Advantage, both with `expiry: "sourceStart"`.

## Granting attacks

*Flurry of Blows (the Monk's Focus overlay).*

```js
{ id: "flurry-of-blows", on: "use.end", do: [{ type: "grantAttacks", count: 2, filter: "unarmed" }] }
```

Granted attacks are open for the turn without another action; the hub shows them as a run of attacks.

## Limiting or raising actions and attacks

*Slow (SRD Items, Spells › 3rd Level); Extra Attack, Two Extra Attacks, Three Extra Attacks (Overlays).*

The budgets are effect changes on `flags.midi-qol.actions.<budget>`, number fields starting at 1; 0 means none:
`actionsMax`, `bonusActionsMax`, `reactionsMax`, `attacksMax` (weapon attacks the Attack action allows).

- The Extra Attack overlays raise `attacksMax` with an `upgrade` to 2, 3 or 4 at priority 40.
- A limit must apply after the upgrades. Slowed's `attacksMax` is an `override` of 1 (an override's default priority
  is 50), so it wins whatever else the creature has; its `reactionsMax` is an override of 0.
- Stinking Cloud's Poisoned: `actionsMax` 0 and `bonusActionsMax` 0.
- `MidiQOL.economy.attacksMax(actor)` reads the result.

## An action or a Bonus Action, not both

*Slow.*

```js
{
  id: "one-action",
  on: "use.configure",
  who: { is: "self" },
  if: "(tags.use.activation === 'bonus' && self.economy?.used?.action) || (tags.use.activation === 'action' && self.economy?.used?.bonus)",
  do: [{ type: "abort", reason: "Slowed: an action or a Bonus Action this turn, not both" }]
}
```

`self.economy` (the rule's holder's) has `used` and `left` (`action`, `bonus`, `reaction`) and `movement`.

## A target drops what it holds

*Command's Drop, Fear (SRD Items).*

```js
{
  id: "drop",
  on: "use.target.saveFailed",
  choose: {
    kind: "items",
    ask: "subject",
    label: "Drop what it holds",
    filter: "item.system.equipped && (item.type === 'weapon' && item.system.type?.value !== 'natural' || item.system.type?.value === 'shield' || item.system.properties?.has('foc'))",
    selected: "held(subject).has(item.id)"
  },
  do: [{ type: "drop", what: "@choices.drop", to: "target" }]
}
```

`ask: "subject"` asks the target's owner, not the caster. What its hands hold is ticked to start (`held(creature)`), and
the ticked items are taken on a time-out. The itemDrop service drops them: midi unequips them; with Midi QOL World they
land on a free square beside the creature.

## An effect until a creature's next turn

*Cloak of Displacement (the sample item), the Protection overlay.*

"Until the start of your next turn" is dnd5e's own expiry with **no round count**: `targetStart` / `targetEnd` for the
creature that has the effect, `sourceStart` / `sourceEnd` for the creature whose item applied it. Set it on the effect
(Duration: no value, Ends: at the start of its bearer's next turn), or on the rule's copy with `expiry`:

```js
{ type: "effect", mode: "apply", what: "mqeProtected0000", to: "target", expiry: "sourceStart" }
```

Two things make such an effect end on the wrong turn:

- **`turnStart` / `turnEnd` are not "its bearer's turn".** Core fires them on the turn of whichever combatant was
  acting when the effect was applied. An effect put on a creature during its attacker's turn ends at the *attacker's*
  next turn, a round late. They are right only for an effect applied on the creature's own turn that should end with
  that turn or its next (a save made as it starts its turn).
- **A round count delays the source and target expiries.** With "1 round" the effect skips that creature's turn in
  the round it was applied (a reaction or an opportunity attack before your own turn) and ends a round late.

Without a count they end on the right turn however the effect is applied: on the user's own turn, on another creature's
turn, or as a reaction or an opportunity attack. The recipe *An effect until the target's next turn, or the user's*
(MidiQOL Recipes › Ending an effect) attaches this to an activity, with the ending as a setting.

An overlay can't change the duration of a base item's effect. It removes that effect and carries its own under another
id (the Protection overlay: `removes: [{ kind: "effect", name: "Protected", id: "oSby0tJpvySxGrjY" }]`), or ends the base
effect with a rule at `turnStart` (the Cloak of Displacement overlay's `restore`).

## Rolling a die and acting on it

*Blink (SRD Items, Spells › 3rd Level).*

```js
{
  id: "blink",
  on: "turnEnd",
  do: [
    { type: "roll", formula: "1d6", as: "blink" },
    {
      type: "effect",
      mode: "apply",
      what: "La5ofK0TnPSTL3iq",
      to: "self",
      if: "(rolls.blink ?? 0) >= 4"
    }
  ]
}
```

The *Ethereal* effect's own duration ends it at the start of the caster's next turn (`sourceStart`, no count); the rule
sets no `expiry`.

## A distance chosen as the rule runs

*Weapon Mastery's Push (Overlays, Classes › Shared, and the sample item).*

"Up to 10 feet" is a choice whose options include 0, used in the action's field by `@choices.<rule id>`. The choice
replaces asking whether to push at all.

```js
{
  id: "push-move",
  on: "use.target.each",
  label: "Push: up to 10 feet away",
  choose: {
    label: "Push",
    options: [
      { value: "10", label: "10 feet" },
      { value: "5", label: "5 feet" },
      { value: "0", label: "0 (no push)" }
    ]
  },
  do: [{ type: "move", push: "@choices.push-move", to: "target" }]
}
```

## Only creatures that can see the area

*Hypnotic Pattern (SRD Items, Spells › 3rd Level).*

The activity's target condition (`midiProperties.targetCondition`) filters the area's creatures before the save:

```
seesPoint(target, workflow?.template?.object?.center)
```

`seesPoint(creature, point)` uses the creature's own senses, walls and darkness: a Blinded creature, or one with a wall
between, is not a target (no save, no effect). For a creature rather than a point: `canSee(target, source)`. A caster
inside its own area saves too.

## Ended by damage, or by a neighbour's action

*Hypnotic Pattern's Hypnotized effect.*

```js
[
  { id: "harmed", on: "damaged", do: [{ type: "end" }] },
  {
    id: "shake",
    on: "action",
    label: "Shake it out of its stupor",
    who: { is: "near", within: 5, of: "self", filter: "near?.actor?.uuid !== self.actor?.uuid" },
    do: [{ type: "end" }]
  }
]
```

## Extra damage when the caster harms the bearer

*Bestow Curse's Cursed Resilience (SRD Items, Spells › 3rd Level).*

```js
{
  id: "necrotic",
  on: "damaged",
  if: "!!use && use.actor?.uuid === origin.actor?.uuid && (!!tags.use.attack || tags.use.kind === 'spell')",
  do: [{ type: "damage", formula: "1d8", damageType: "necrotic", to: "self" }]
}
```

Each curse is its own activity and effect, and each effect carries its own rule; the Curse Ability activity lets the
caster pick the ability's effect (`midiProperties.chooseEffects`).

## Healing each turn that fire or acid stops

*Regeneration (Troll, Troll Limb: Sample Items, Features › Monster Features).*

One rule on a passive effect, on two events: damage sets its `stopped` count (kept on the effect), the turn start heals
by the creature's own heal activity unless stopped, then sets the count back to 0.

```js
{
  id: "regeneration",
  on: ["damaged", "turnStart"],
  do: [
    {
      type: "counter",
      name: "stopped",
      set: 1,
      if: "!!event.damage && ((taken?.acid ?? 0) > 0 || (taken?.fire ?? 0) > 0)"
    },
    {
      type: "use",
      activity: "5cGvjZJIJVicjJ3d",
      to: "self",
      if: "!event.damage && !counts.stopped && self.attributes.hp.value >= 0 && self.attributes.hp.value < self.attributes.hp.effectiveMax"
    },
    {
      type: "effect",
      mode: "remove",
      what: "dead",
      to: "self",
      if: "!event.damage && !counts.stopped && self.attributes.hp.value >= 0 && self.attributes.hp.value < self.attributes.hp.effectiveMax"
    },
    { type: "counter", name: "stopped", set: 0, if: "!event.damage" }
  ]
}
```

Using an activity (rather than a `heal` action) heals by the creature's own activity, on its own card.

## Setting a stored field

*Spare the Dying (SRD Items, Cantrips).*

```js
{
  id: "reset-death-saves",
  on: "use.target.each",
  do: [
    { type: "update", to: "target", field: "system.attributes.death.success", value: "0" },
    { type: "update", to: "target", field: "system.attributes.death.failure", value: "0" }
  ]
}
```

`update` sets one stored field of the subject's actor (its token with `document: "token"`) to a value or a formula. It
refuses derived fields and a token's position.

## Rules on a summoned creature

*Flaming Sphere's sphere (the Flames overlay, Overlays › Monster Features › Traits).*

dnd5e's summon creates the creature with its features. An overlay on the feature carries the rule; the feature's
identifier (`flames`) is generic, so the overlay is narrowed to that one item with `itemIds`:

```js
overlay: { identifier: "flames", rules: "2024", version: "1", itemIds: ["phbftFlamingSphe"] }
```
```js
{
  id: "flames",
  on: "turnEnd",
  who: { is: "near", within: 5, of: "self" },
  do: [{ type: "use", activity: "dnd5eactivity000", to: "target" }]
}
```

A near rule hears the events of the creature near its holder: at `turnEnd` that creature is the event's `target`
(the one whose turn ends), and in the rule's conditions it is also `near`.

## One overlay for many creatures: role effects and creature settings

*Swallow, Engulf (Overlays › Monster Features › Actions).*

Every 2024 creature's Swallow has the same base effect id, named per creature. The overlay carries one effect with that
id, flagged `overlayRole: true`: its rules join the creature's own effect rather than adding another
(`VOHv1LyO3hHolZXo` for Swallow, `vsa7d6xWOAvWdOWM` for Engulf).

What differs by creature is a setting (`configSpec`) with a default and `byCreature` values, keyed by a creature's id
or identifier. Rules read it as `config.<key>`:

```js
{
  key: "regurgitateDC",
  label: "Regurgitation save DC",
  type: "number",
  default: 20,
  byCreature: { behir: 14, kraken: 25, "purple-worm": 22, remorhaz: 15 }
}
```

Behaviour only some creatures have is a setting off by default and on for those creatures, its rules checking it
(Engulf's `engulfByMoving` and `pullOut`: the Gelatinous Cube).

## Light or darkness over an area

*Daylight, Darkness (SRD Items).*

The activity's `regionLight`: `{ enabled: true, bright: 15, dim: 15, negative: true }`. `negative: true` makes
it a darkness source.

## Conditions: what is not available

- `Object` and other globals aren't in the condition sandbox: `Object.values(...)` fails (the rule warns and does
  nothing). Read what you need from `use`, `target`, `event` and the helpers.
- Array and string methods such as `flat`, `map`, `some`, `join`, `split` are allowed; methods that change an array
  (`push`, `sort`, `splice`) are not.
- `moves` comes after a move (`event.forced` tells forced movement apart); to stop a move, use `leavesDistance`.
- The rule holder's roll data is on `self` only (`self.attributes.hp.value`, `@self.prof`, `self.economy`): nothing
  of a creature is at the top level of a rule's data, and a bare `attributes`, `prof`, `items`, `tokenUuid` or `actor`
  is reported as an error (it reads as nothing). Every creature is named: `self`, `source`, `target`, `origin`, `near`.
  Pass `self` (or `target`, `source`) to helpers that need the creature, such as `hasEffect(self, ...)`.
