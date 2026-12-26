# midi-next: rules

What rules can do, with worked examples. Start: [midi-next](midi-next). Moving on-use macros across:
[From on-use macros to rules](https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md). Every key of
a rule and every action, with its parameters and where it can act: [Action reference](midi-next-Action-Reference).
Every event: [rule events](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-events.md).

A **rule** is a few lines of data saying *when* something happens, *whose* event it is, *whether* it applies, and
*what* midi then does. midi runs it itself: no macro, no hook, nothing to install. Many automations that needed a macro
before 14.20 are now a rule or two, and the rules for every sample item in Midi QOL Content are short enough to read.

**Tested, but not exhaustively.** Many combinations of a rule's events, conditions and actions have been tested
(the sample items' and SRD items' tests among them), but not all combinations, so bugs may well exist. If a rule
doesn't do what it says, please report it with the rule's JSON.

Where a rule is kept decides when it can run at all, before its event or its condition is looked at. A rule on an
**item** runs while the creature has the item (a weapon or armour equipped, an attuned item attuned). A rule on an
**effect** runs only while that effect is active on a creature, so applying and ending the effect switches the rule on
and off. A rule on an **area** or a scene **object** (a door, a tile, a region) runs only for the creatures that enter
the area or use the object. Choosing the home is the first control over which rules fire:
[when a rule is active](#when-a-rule-is-active).

The rules editor lists each rule as a sentence ("When the bearer is hit, if the attacker is the one who applied this,
deal 1d6 necrotic damage to the target") and edits it as an outline of its keys ([the rules editor](#the-rules-editor)).
This guide shows rules as **rule text**: short, and exactly what you paste into an effect change or a module's code.

**Rule text** is JavaScript object notation: keys that are plain names need no quotes (`on`, `do`, `who`, `if`),
text values are in quotes, single or double, and a trailing comma or a `//` comment is fine. Strict JSON, with every
key quoted, is read too, so text copied from an export or the console works as it is. A key that isn't a plain name
keeps its quotes (`"flags.midi-qol.x"`). midi writes rule text the same way (`MidiQOL.entries.formatText(rules)`;
`MidiQOL.entries.parseText(text)` reads it), and in module code a rule is simply a JavaScript object.

## Contents

1. [Where rules live](#1-where-rules-live)
2. [A rule's parts](#2-a-rules-parts)
3. [Worked examples](#3-worked-examples)
4. [Events](#4-events)
5. [Actions](#5-actions)
6. [Conditions](#6-conditions)
7. [Offers, costs, limits and choices](#7-offers-costs-limits-and-choices)
8. [Rules from a module: registered rules and overlays](#8-rules-from-a-module-registered-rules-and-overlays)
9. [Checking a rule](#9-checking-a-rule)

## 1. Where rules live

A rule is kept on the document it belongs to, and that document decides whose events it hears by default. This
is new: before 14.20 automation hung off an item's use (on-use macros) or an effect's change keys. Now an actor, an
activity, an effect or a placed object can each carry its own rules.

| Home | Stored at | Default `who` | Typical use |
|---|---|---|---|
| **Activity** | the activity's `flags.midi-qol.entries` | `this`: uses of this activity | a save with advantage for Large targets; a damage retype for one activity; an area's turn-end save |
| **Item** | `flags.midi-qol.entries` | `this`: uses of this item | a weapon's bonus damage against dragons; a feat (`who: self`) that watches every use its owner makes |
| **Effect** | `flags.midi-qol.entries` on the effect | `self`: the creature the effect is on (its bearer) | Hex on the target; Sanctuary's ward; Regeneration at turn start; the save to end a condition |
| **Enchantment** | `flags.midi-qol.entries` on the enchantment | as the enchanted item's | a spell that enchants a weapon: its rules belong to the weapon while the enchantment lasts |
| **Actor** | `flags.midi-qol.entries` on the actor | `self`: the creature itself | creature-wide behaviour set by a module or script (there is no sheet editor for an actor's rules yet) |
| **Object** | a module's own field (Midi QOL World: `flags.midi-qol-world.interactable.entries` on a tile, door, region...) | the creature acting | a lever that opens a door; a chest's trap; an inscription to read; a pressure plate |
| **Registry / overlay** | `MidiQOL.rules.register`, or an overlay item in a compendium | as the home it names | a module automating an item it doesn't ship: matched by the item's identifier (section 8) |

### When a rule is active

A rule is only looked at when its home is in play. That is checked first; the rule's `on`, `who` and `if` are read
only for the rules that pass it.

| Home | Its rules are read | So the rule stops when |
|---|---|---|
| **Item**, about its own uses (no `who`, at a `use.` event) | whenever the item is used, equipped or not | never: using the item is what triggers it |
| **Item**, about its owner (`who: self`, a creature `near`, or no `who` at an event that isn't a use's) | while the item is on the creature and in use: a weapon or piece of equipment is equipped, and an item that requires attunement is attuned. Any other item (a feat, a spell, a consumable): for as long as the creature has it | it is unequipped, its attunement ends, or it leaves the creature |
| **Activity** | as its item's. A rule about its own uses hears that activity's uses only, not the item's other activities' | as its item's |
| **Enchantment** | while the enchantment is applied to an item and active; then as that item's own rules | the enchantment ends or is disabled |
| **Effect** | while the effect is applied and active on a creature: not disabled, and not suppressed (dnd5e suppresses the effects of an unequipped or unattuned item). The creature it is on (its bearer) is the rule's `self` | the effect ends, expires, is disabled or is suppressed |
| **Actor** | always | never |
| **Area** (the rules of the activity that placed it, and of its item, at `area.` events) | for each creature the area's settings let in (who it affects, reach, line of effect) that enters, leaves, moves in, or starts or ends its turn in the area, while the activity's region behaviour is on | the area is removed |
| **Object** (Midi QOL World: a tile, door, light, region...) | when a creature uses the object, or opens the door, or enters the region: the object's rules run for that creature, and no other object's | the object is deleted, or its own state says so (a rule's `if` on `event.object.state`) |

What follows from this:

- **An effect is a switch.** Rules that should apply only for a time, or only to some creatures, go on an effect: they
  run for exactly as long as the effect is on a creature, and the effect's duration, special duration or concentration
  ends them. Hex's damage rule is on the "Hexed" effect, so it exists only on the hexed target and only while Hex
  lasts. The same rule on the spell itself would need a condition to find the target and nothing would end it.
- **An item's effects carry their rules with them.** A rule on an item's effect does nothing while the effect sits on
  the item unapplied. Applied to a target it runs there, for the target. An item's passive effect (one that transfers
  to the item's owner) is active on the owner, so its rules run for the owner, and stop when dnd5e suppresses it.
- **An item's rule about its owner is always on** while the item is in use. Lucky, a feat's reaction, a magic weapon's
  bonus against dragons: there is nothing to apply. To make such a rule switchable, give it `offer: "toggle"`
  (section 7) or move it to an effect.
- **An effect's rule can hear its origin too.** With `who: { is: "origin" }`, or at `originTurnStart` /
  `originTurnEnd`, a rule on an applied effect runs at the events of the creature whose use applied it, while the
  bearer is in the combat (with no combat: on the viewed scene).
- **A `near` rule is heard on the holder's scene.** `who: { is: "near", within: 10, of: "self" }` on an item in use or
  an active effect runs for creatures on the same scene within that distance of its holder.
- **Area and object rules don't belong to a creature.** They run for whoever comes to them, which is why a trap or an
  inscription needs no effect on anyone.

Where to edit them: with midi-qol alone, an activity's rules are on its **Rules** tab, and an item's and an effect's
in the sheet's Midi QOL settings window (header menu → Rules). dnd5e's item and container sheets also have a **Midi
rules** tab that reads the item's rules in words; clicking a rule opens it for editing, and the Midi QOL settings
button is there when another part of the settings applies. With
**[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** active they are all in its item view, one window for
the whole item ([where you edit](midi-next-Authoring-and-Overlays#where-you-edit)). Midi QOL World's objects keep
their rules in the object's own settings, or in the item view with the Editor.

### The rules editor

Wherever a document's rules are edited, they are shown the same way, a scene object's (Midi QOL World) included.

**As sentences** (how the list opens). Each rule is a read-only sentence. A rule with a `label` is headed by it, with
its words beneath; one without is named by its words: its event, whose event it is, its condition, its choice and how
it is offered. Its actions follow in words, one line each; the actions a `save`, `check` or other action runs on its
result are indented under it, headed "If it succeeds:" and "If it fails:", and a table's rows under the table. Each
rule has buttons to move it up or down and to delete it; **Add a rule** at the end adds one.

**As an outline.** Clicking a rule's words, or one of its actions' lines, opens that rule as an outline of its JSON
(**Done**, the ✓ in its head, closes it again); **Show as an outline** shows every rule so, and **Show as sentences**
goes back.

- One row per key the rule has, the key's name beside its value (the key's label is its tooltip). A rule always shows
  `on`, `if` and `do`; an action, the keys its type starts with.
- A rule's head holds its `id`; an action's head holds its `type`, a dropdown. Changing the type starts the action
  afresh with the new type's keys, keeping its `if`, its `label`, and its branches when the new type has them.
- Each block folds (the arrow in its head) to one line: its name and a summary of its keys.
- Keys that hold a block are indented under their key: a rule's `do`, an action's branches, a group of keys
  (`limit`, `cost`, `near`...), and lists of records (a list of `who`, an `examine`'s results), whose records have
  their own add and delete buttons. An "Add an action…" dropdown ends each list of actions.
- A dashed dropdown at the end of each block, "+ key, key, key…", lists the keys that block's type takes and it lacks.
  Picking one adds its row; nothing is stored until it has a value.
- The × at the end of a row removes that key. The keys always shown have none.
- A condition (`if`, a `who` filter, a `value`) keeps its condition builder and editor buttons. A key with a fixed set
  of values is a dropdown, or a tag list where it takes several; the names of the item's activities and effects stand
  for their ids.
- A key no field knows, or a value its field can't show, is shown and edited as its JSON.

Two kinds of editing are in the [Midi QOL Editor](https://github.com/tposney/midi-qol-editor) module, not midi
itself: editing inside a sentence (inputs in the words of an opened action) and the inspector's condition-builder rows.

## 2. A rule's parts

```js
{
  id: "hex.damage",
  on: "hit",
  who: { is: "self" },
  if: "source.actor?.uuid === origin.actor?.uuid",
  label: "Hex",
  do: [{ type: "damage", formula: "1d6", damageType: "necrotic", to: "target" }]
}
```

| Field | Meaning |
|---|---|
| `id` | Unique on its document. No dots in a new id: a rule's counts are stored under it |
| `on` | The event, or a list of events. Section 4 |
| `who` | Whose event: `this` (this item's/activity's uses), `self` (the creature that has the rule: an item's owner, an effect's bearer; a rule stored with the older `owner` or `bearer` doesn't run, with a warning), `origin` (the creature whose use applied the effect), or `{ is: "near", within: 5, of: "self", filter: "…" }` (a creature within 5 ft, or `"reach"`, that passes the condition). Left out: the home's default. An `action` rule may give a list: who may take it |
| `if` | A condition (section 6). Left out: always |
| `label`, `description` | What cards and prompts call it |
| `do` | The actions, run in order. Section 5. Each action may have its own `if`, and an `on` when the rule has several events |
| `offer` | How it is taken: automatically (`always`, the default), asked (`ask`), in the reaction prompt, as a sheet toggle, or in the casting dialog. Section 7 |
| `choose` | A choice the player makes as the rule is taken (a damage type, targets, items, a number, a share of a total...). Section 7 |
| `activity`, `cost` | What taking it spends: one of the item's activities (its uses, slot, action) and uses from other items. Section 7 |
| `limit` | How often it can happen: `{ per: "turn", max: 1 }`. Section 7 |
| `group`, `groupLimit`, `stacks` | Rules that compete: one use takes at most `groupLimit` (default 1) of a group, unless a rule `stacks`. Section 7 |
| `priority` | Among the rules at one event, higher runs first (default 0; equal ones in the order found) |
| `settings` | The settings scope the rule reads: that scope's values stand over the item's own of the same key. [Rule techniques](midi-next-Rule-Techniques#a-setting-that-names-one-of-the-items-parts) |
| `distance` | For `entersDistance` / `leavesDistance`: the distance watched, `{ within: 10, of: "origin" }` |

`offer`, `choose`, `cost`, `limit` and `group` are parts of the **rule**, not actions: they say how the rule is
taken, before any of its actions run. To ask the player something in the middle of the actions (after a failed
save, say), use the `ask` action instead.

Actions with a result take lists of further actions to run on it. `save` takes `ifSaved` / `ifFailed`, `check`
`ifPassed` / `ifFailed`, and `use` the pair for what its activity rolls (an attack's `ifHit` / `ifMissed`); the others
(`ask`, `move` and more) take `then` (on a success) and `else` (on a failure). Which actions have a result, and what it is:
[then and else](midi-next-Action-Reference#then-and-else).

## 3. Worked examples

Each of these is the complete automation of the item: the rule is all there is. They are taken from Midi QOL
Content's sample items unless marked otherwise.

### A weapon: extra damage against one creature type (Dragon Slayer, item)

```js
{
  id: "dragon-slayer",
  on: "use.target.hit",
  label: "Dragon Slayer",
  if: "isA(target, 'dragon')",
  do: [{ type: "damage", formula: "3d6", to: "target" }]
}
```

`use.target.hit` runs once for each target the item's attack hit, with that target as `target`.

### A curse that follows its target (Hex, on the effect it applies)

```js
[
  {
    id: "hex.damage",
    on: "hit",
    if: "source.actor?.uuid === origin.actor?.uuid",
    do: [{ type: "damage", formula: "1d6", damageType: "necrotic", to: "target", label: "Hex" }]
  },
  { id: "hex.drop", on: "droppedToZero", do: [{ type: "end" }] }
]
```

The rules are on the *Hexed* effect, so they hear the hexed creature's events: `hit` is "the bearer is hit". `source`
is the attacker, `origin` the caster who applied Hex, so only the caster's hits add the damage. `end` ends the effect
that holds the rule. That leaves the caster free to move Hex to a new target.

### A ward that makes attackers save (Sanctuary, on the effect)

```js
[
  {
    id: "ward",
    on: "targeted",
    label: "Sanctuary",
    if: "(!!tags.use.attack || (tags.use.kind === 'spell' && !!use?.activity?.hasDamage)) && !tags.use.area",
    do: [
      {
        type: "save",
        ability: "wis",
        dc: "@origin.dc",
        by: "source",
        ifFailed: [{ type: "retarget", to: "choose", orLose: true }]
      }
    ]
  },
  { id: "ward.end", on: ["attacks", "casts", "dealsDamage"], do: [{ type: "end" }] }
]
```

The attacker (`by: "source"`) saves against the caster's spell DC; on a failure it must choose a new target or lose the
attack. The ward ends as soon as the bearer attacks, casts or deals damage.

### An area: save on entering and at turn end (Spirit Guardians, on the casting activity)

```js
{ id: "guardians", on: ["area.entered", "area.turnEnd"], do: [{ type: "use", activity: "spirit-guardians-save" }] }
```

and on the save activity, the caster's alignment changes the damage type:

```js
{
  id: "necrotic",
  on: "use.configure",
  if: "/evil/i.test(self.details.alignment ?? '')",
  do: [{ type: "change", retype: { from: ["radiant"], to: "necrotic" } }]
}
```

`use` runs another activity of the item, with its normal card, save and damage. Rules on an activity that places an
area hear that area's events (`area.entered`, `area.left`, `area.turnStart`, `area.turnEnd`, `area.ended`). The
choices made as the area was placed are kept on it: its rules read them as `choices.<id>`.

### A glyph that explodes once (Glyph of Warding's explosive rune)

On the activity that inscribes the glyph (a hidden 10-foot circle). The first chosen creature to step onto it sets off
the *Explosive Rune* activity, a 20-foot sphere placed at the glyph's centre, and the glyph ends. At an area's events
`target` is the creature in the area; `event.moved` is false for a creature already there as the glyph appeared.

```js
{
  id: "explode",
  on: "area.entered",
  if: "event.moved && (!choices.creatures?.length || isA(target, choices.creatures))",
  do: [{ type: "use", activity: "dnd5eactivity100", place: "area" }, { type: "end" }]
}
```

### Regeneration that fire and acid stop (a Troll's, on its Regeneration effect)

```js
{
  id: "regeneration",
  on: "turnStart",
  label: "Regeneration",
  if: "self.attributes.hp.value < self.attributes.hp.effectiveMax && !((takenSinceTurn.fire ?? 0) > 0 || (takenSinceTurn.acid ?? 0) > 0)",
  do: [{ type: "use", activity: "5cGvjZJIJVicjJ3d", to: "self" }]
}
```

`takenSinceTurn` is the damage the creature has taken, by type, since its last turn started. midi records it as part
of the damage's own update, so it costs no extra database write.

### A condition you end with a save (Sword of Wounding, on the wound effect)

```js
[
  {
    id: "cannot-heal",
    on: "healing",
    do: [{ type: "damageChange", stage: "complete", multiplier: 0, damageTypes: ["healing"] }]
  },
  {
    id: "close-wound",
    on: "turnEnd",
    do: [{ type: "save", ability: ["con"], dc: "15", ifSaved: [{ type: "end" }] }]
  }
]
```

### Damage each turn, and an action to break free (Ensnaring Strike, on the Ensnared effect)

```js
[
  {
    id: "vines",
    on: "turnStart",
    do: [{ type: "damage", formula: "(@origin.spellLevel)d6", damageType: "piercing" }]
  },
  {
    id: "free",
    label: "Break free (Athletics)",
    on: "action",
    who: [{ is: "self" }, { is: "near", within: "reach", of: "self" }],
    do: [{ type: "check", ability: "str", skill: ["ath"], dc: "@origin.dc", ifPassed: [{ type: "end" }] }]
  }
]
```

An `action` rule is an action a creature can take on its turn, and its `who` says who may take it; a list means any of
them. Here that is the bearer (`self`), or a creature that can reach the bearer: `near` is measured from `self`, and
`within: "reach"` is the helper's own melee reach. Whoever takes it spends their action and rolls the check.
`@origin` reads the use that applied the effect: its spell level and DC.

### Advantage on some saves (Necklace of Adaptation, item)

```js
{
  id: "adaptation",
  on: "roll.preRoll",
  who: { is: "self" },
  if: "event.kind === 'save' && !!tags.use?.statuses?.has('poisoned')",
  do: [{ type: "modifier", mode: "advantage", rolls: "save" }]
}
```

### A reaction that reduces damage (Song of Defense, item)

```js
{
  id: "song",
  on: "damaging",
  offer: "reaction",
  activity: "mqeSongDefense00",
  if: "hasEffect(self.actor, 'bladesong')",
  do: [{ type: "damageChange", stage: "flatReduction", amount: "-5" }]
}
```

`damaging` is "about to take damage": the damage is worked out and not yet applied, so the change still counts.
Damage that works out to none (immunity, a save for no damage, Evasion) raises no `damaging` rule and offers no damage reaction.
`offer: "reaction"` puts it in the bearer's reaction prompt and spends the reaction; `activity` is the item's activity
that pays (its spell slot or uses). `hasEffect(self.actor, 'bladesong')`: an effect from the item whose identifier is
`bladesong` (see [Rule techniques](midi-next-Rule-Techniques#identifiers-and-ids-never-names)).

### A choice on every use (Lucky, item)

```js
[
  {
    id: "advantage",
    on: ["roll.preRoll", "roll.preResult"],
    offer: "ask",
    activity: "luckyAdvantage00",
    if: "['attack', 'check', 'save'].includes(event.kind)",
    do: [{ type: "bonus", kind: "mode", mode: "advantage" }]
  },
  {
    id: "disadvantage",
    on: "attacked",
    offer: "ask",
    activity: "luckyDisadvanta0",
    do: [{ type: "bonus", kind: "mode", mode: "disadvantage", rolls: "attack" }]
  }
]
```

### A feat that watches its owner's uses (Blessed Healer, item)

```js
{
  id: "blessed-healer",
  on: "use.end",
  who: { is: "self" },
  if: "!!tags.use.spellSlot && tags.use.healedOthers > 0",
  do: [{ type: "heal", formula: "2 + @tags.use.spellSlot", to: "self" }]
}
```

`who: self` makes an item's rule hear every use its owner makes, not only the item's own.

### Once a turn (Slayer's Prey, on the Marked effect)

```js
{
  id: "prey",
  on: "hit",
  limit: { per: "turn" },
  if: "source.actor?.uuid === origin.actor?.uuid && use.activity?.attack?.type?.classification !== 'spell'",
  do: [{ type: "damage", formula: "1d6", to: "target" }]
}
```

### Someone else's event (Sentinel, overlay)

```js
[
  {
    id: "guardian-hit",
    on: "use.hit",
    who: { is: "near", within: 5, of: "self", filter: "near?.actor?.uuid !== self.actor?.uuid" },
    if: "(workflow?.hitTargets?.documents ?? []).some(t => t.actor?.uuid !== self.actor?.uuid)",
    do: [{ type: "opportunityAttack" }]
  },
  {
    id: "halt",
    on: "use.target.hit",
    who: { is: "self" },
    if: "tags.use.reaction === 'isOpportunity'",
    do: [{ type: "effect", mode: "apply", what: "B0d2x2p98X9D3vRh", to: "target" }]
  }
]
```

A `near` rule hears events about creatures within the distance: here, a creature within 5 ft that hits someone else.
`B0d2x2p98X9D3vRh` is the Halted effect's id on the Sentinel feat (the same id in the SRD and the PHB's packs).
You don't type it: in the rules editor the effect action's `what` dropdown lists the item's effects by name (and the
conditions), and picking one stores the effect's id. The id appears only in the rule text. A rule you write by
hand for your own item can name the effect instead (`what: "Halted"`): midi tries `what` as an id first, then as the
name of one of the item's effects. Sentinel's overlay keeps the id because it is shipped content: dnd5e gives effects no
identifier, and a translated world (Babele) renames the effect, which would break a name. To read an id by hand, open
the effect's sheet: its header's ID button copies the id (right-click) or the uuid (click).

### A pick and a follow-up (Elemental Attunement's strike, on its effect)

```js
{
  id: "element",
  on: "use.damageRolled",
  if: "tags.use.attack",
  choose: { kind: "damageType", options: ["acid", "cold", "fire", "lightning", "thunder"] },
  do: [{ type: "change", retype: { to: "@choices.element" } }]
}
```

`choose` asks the player as the rule is taken; the answer is `choices.<id>` for this rule's actions and the use's later
rules.

### Metamagic: offered when casting, paid in sorcery points (Quickened Spell, overlay)

```js
{
  id: "quickened",
  label: "Quickened Spell",
  who: { is: "self" },
  offer: "casting",
  group: "metamagic",
  cost: { amount: 2, from: ["metamagic-adept", "font-of-magic"], label: "midi-qol.Metamagic.SorceryPoints" },
  on: "use.configure",
  if: "tags.use.kind === 'spell' && tags.use.activation === 'action'",
  do: [{ type: "change", activation: "bonus" }]
}
```

`offer: "casting"` adds it to dnd5e's casting dialog; `cost` takes the points from the first of those items with uses
left; `group` with `groupLimit` limits how many metamagic options one cast takes.

### Counted results (Mirror Image, on its effect)

```js
{
  id: "duplicates",
  on: "hit",
  do: [
    {
      type: "table",
      formula: "(3 - @counts.destroyed)d6kh",
      rows: [
        {
          range: [3, 6],
          label: "A duplicate is hit and destroyed",
          do: [
            { type: "retarget", to: "none" },
            { type: "counter", name: "destroyed" },
            { type: "end", if: "counts.destroyed >= 3" }
          ]
        }
      ]
    }
  ]
}
```

`counter` adds 1 to a count kept on the effect for this rule, read as `counts.destroyed`; `table` rolls and runs the
matching row's actions.

### While held, one at a time (Shillelagh, sample item)

The cast enchants the caster's club or quarterstaff (dnd5e's enchant activity, one enchantment per level band) and,
by a rule on the item, gives the caster a Shillelagh effect:

```js
{
  id: "shillelagh-cast",
  on: "use.effects",
  do: [{ type: "effect", mode: "apply", what: "mqsShillelaghMrk", to: "self" }]
}
```

No rule ends either: durations do.

- The caster's effect is single-application (`flags.dae.stackable: "noneName"`), so a second cast replaces it, and the
  weapon's enchantment depends on it (dnd5e's `flags.dnd5e.dependentOn`): casting again replaces both.
- Each enchantment has the special duration **Unequipped** (`flags.dae.specialDuration: ["unequipped"]`): it ends
  when its item is unequipped or leaves its owner. On an effect an item applied to its owner, it ends that effect the
  same way.
- The enchantment's own rules ask Force or the weapon's normal type on a hit
  ([changing the damage type after the roll](midi-next-Rule-Techniques#changing-the-damage-type-after-the-roll)).

### An object in the world (Midi QOL World: a lever)

```js
[
  { id: "toggle", on: "object.used", label: "Pull the lever", do: [{ type: "objectState", step: "next" }] },
  { id: "door", on: "object.state", do: [{ type: "door", door: "<door id>", state: "follow" }] }
]
```

Objects use the same engine, actions and conditions as items, plus the events and actions their module registers.

For smaller pieces that recur across items (ending a concentration spell, a remembered choice, who the caster's allies are...), see [Rule techniques](midi-next-Rule-Techniques).

## 4. Events

The full list with descriptions is [rule events](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-events.md). The main groups:

| Group | Events |
|---|---|
| A use of this item or activity | `use.configure` (before checks and costs), `use.targeted`, `use.attack`, `use.hit`, `use.missed`, `use.damageRoll`, `use.damageRolled`, `use.saves`, `use.effects`, `use.completed`, `use.end`; per target `use.target.each`, `use.target.hit`, `use.target.missed`, `use.target.saveFailed`, `use.target.saveSucceeded` |
| Something happening to the bearer | `targeted`, `attacked`, `hit`, `missed`, `saveRequested`, `saveSucceeded`, `saveFailed`, `damaging`, `damaged`, `healing`, `bloodied`, `droppedToZero`, `dies`, `gainsCondition` |
| The bearer acting | `attacks`, `casts`, `dealsDamage`, `acts` (it took a generic action: `event.action` is its id, as `midi-qol.hide`), `roll.preRoll`, `roll.preResult`, `roll.postResult`, `spendingReaction` (about to spend its reaction; `abort` keeps it) |
| Time | `turnStart`, `turnEnd`, `roundStart`, `originTurnStart`, `originTurnEnd` (the turn of whoever applied the effect) |
| The effect itself | `started`, `ended` |
| Movement | `moves`, `reachEntered`, `reachLeft`, `entersSpace`, `spaceEntered`, `entersDistance`, `leavesDistance` (the creature's own move crossing the rule's `distance`; `abort` stops it there) |
| Areas | `area.entered`, `area.left`, `area.moved` (each move into or within it, teleports not counted), `area.turnStart`, `area.turnEnd`, `area.ended`, `area.cover` (a use's line to a target crosses the area: a `cover` action gives that target cover from it; Wind Wall) |
| Offered | `action` (an action to take on a turn), `reactionOffers` (change what a reaction prompt offers), `overtime.actionRoll` (the bearer rolls an action save from its card) |
| Questions midi asks | `cover`, `perception` (a rule answers: Sacred Flame ignores cover; Shining Smite denies Invisible) |
| Anything else | `point:<id>` (a step of a use) and `fact:<id>` (something that happened): [FactsAndPoints](https://github.com/tposney/midi-qol/blob/midi-next/docs/FactsAndPoints-2026-12-03.md) |

`damaged` runs as soon as damage is applied, however it was applied: a use, a damage card's Apply, another module's
`applyDamage`. `event.total`, `event.hpLost` and `taken.<type>` hold what was taken; `source` is absent for damage applied
outside a use. Damage or healing dealt outside a use (`MidiQOL.applyTokenDamage`, a rule's damage dealt at once) also raises the target's `damaging` and `healing` rules, so
their `damageChange` and `transfer` apply; a creature whose damaging rules are already running is not asked again.

### Who is who, and what each event gives

At every event a rule's condition reads `source` (who does what the event is about) and `target` (who it is done to,
or happens to), beside `self` and `origin`; the table says who they are at each event, and which `event.*` fields it
gives. It is generated from midi's own description of its events (`lib/entries/eventFields.ts`).

<!-- event-fields:start -->
<!-- Generated from midi-qol-next lib/entries/eventFields.ts (npm run api, then node tools/wikiEventFields.mjs): do not edit here -->
`source` does what the event is about, `target` is who it is done to or happens to; either is absent where the event has none (never `self` by default). Everywhere: `self`, `origin`, `config`, `counts`, `entry`, `choices`, `takenSinceTurn`, `self.economy`. A use's `use`, `targets`, `outcomes`, `rolls`, `tags.use.*` and `tags.result.*` only where it says so; `tags.target.*` read the target, with or without a use.

| Event | source | target | event.* | Use |
|---|---|---|---|---|
| `action` | the creature taking the action | the effect's bearer | `effect`: the effect holding the rule; `outcome`: the result of a roll already made, when given | no |
| `acts` | the creature taking the action | the creature it acts on, when it acts on one | `action`: the action's id (midi-qol.hide, midi-qol.search...); `provider`: what carried it out (absent: the built in way); `variant`: the action's variant, when it has them | no |
| `area.cover` | the use's user | the target whose line crosses the area | `region`: the area's region (uuid) | yes |
| `area.ended` | the creature that placed the area | — | `region`: the area's region (uuid); `area`: `{ tokens, center, elevation, counts }` as it ended; `choices`: the choices the area's use made | no |
| `area.entered` | the creature that placed the area | the creature in the area | `region`: the area's region (uuid); `spellLevel`: the level the area was cast at; `choices`: the choices the area's use made; `moved`: it moved in (not placed); `forced`: forced movement; `cancel`: on a move: a function, the move is undone | no |
| `area.left` | the creature that placed the area | the creature in the area | `region`: the area's region (uuid); `spellLevel`: the level the area was cast at; `choices`: the choices the area's use made; `moved`: it moved out; `forced`: forced movement; `cancel`: on a move: a function, the move is undone | no |
| `area.moved` | the creature that placed the area | the creature in the area | `region`: the area's region (uuid); `spellLevel`: the level the area was cast at; `choices`: the choices the area's use made; `travelled`: feet travelled inside; `forced`: forced movement | no |
| `area.turnEnd` | the creature that placed the area | the creature in the area | `region`: the area's region (uuid); `spellLevel`: the level the area was cast at; `choices`: the choices the area's use made | no |
| `area.turnStart` | the creature that placed the area | the creature in the area | `region`: the area's region (uuid); `spellLevel`: the level the area was cast at; `choices`: the choices the area's use made | no |
| `attacked` | the use's user | the bearer (the creature it is done to) | `roll`: the attack roll; `total`: the attack total; `ac`: the target's AC; `critical`: a critical hit; `fumble`: a fumble | yes |
| `attacks` | the use's user | — | — | yes |
| `bloodied` | — | the bearer | `hp`: `{ before, after, max }` | no |
| `casts` | the use's user | — | — | yes |
| `combatEnd` | — | each combatant in turn | — | no |
| `combatStart` | — | each combatant in turn | — | no |
| `cover` | the use's user | the target asked about (none: the use's own question) | — | yes |
| `damaged` | the use's user (none for damage applied outside a use) | the creature damaged | `total`: the damage in all; `hpLost`: the hit points it cost; `damage`: `{ rolled, applied }`, each by type (`taken`: what it took by type) | in a use |
| `damaging` | whoever deals it: the use's user, else the damage's source when known | the creature to be damaged | `total`: the damage (or healing) in all; `damage`: `{ rolled, applied }`, each by type: worked out, not yet applied | in a use |
| `dealsDamage` | the bearer (its use's user) | the creature damaged | — | yes |
| `dies` | — | the bearer | `effect`: the dead status's effect | no |
| `droppedToZero` | — | the bearer | `hp`: `{ before, after, max }` | no |
| `ended` | — | the effect's bearer | `effect`: the effect | no |
| `entersDistance` | the mover | the creature the distance is measured from | `within`: the distance (feet); `movementAction`: how it moves (walk, fly...); `cancel`: a function: the move stops there | no |
| `entersSpace` | the mover | the creature whose space it entered | `movementAction`: how it moves (walk, fly...) | no |
| `gainsCondition` | the creature whose item, activity or enchantment made the effect | the bearer | `effect`: the effect; `status`: the status it gained | no |
| `healing` | whoever heals it: the use's user, else the healing's source when known | the creature to be healed | `total`: the damage (or healing) in all; `damage`: `{ rolled, applied }`, each by type: worked out, not yet applied | in a use |
| `hit` | the use's user | the bearer (the creature it is done to) | `roll`: the attack roll; `total`: the attack total; `ac`: the target's AC; `critical`: a critical hit; `fumble`: a fumble | yes |
| `leavesDistance` | the mover | the creature the distance is measured from | `within`: the distance (feet); `movementAction`: how it moves (walk, fly...); `cancel`: a function: the move stops there | no |
| `missed` | the use's user | the bearer (the creature it is done to) | `roll`: the attack roll; `total`: the attack total; `ac`: the target's AC; `critical`: a critical hit; `fumble`: a fumble | yes |
| `moves` | the mover | — | `travelled`: feet moved; `cost`: movement spent; `movementAction`: how it moves (walk, fly...); `forced`: forced movement or a teleport; `from`: where it started; `to`: where it ended | no |
| `originTurnEnd` | — | — | — | no |
| `originTurnStart` | — | — | — | no |
| `overtime.actionRoll` | — | the effect's bearer | `roll`: the action's save or check; `rollFlags`: its flags | no |
| `perception` | the use's user | the target asked about (none: the use's own question) | — | yes |
| `reachEntered` | the mover | the bearer (whose reach it entered) | `movementAction`: how it moves (walk, fly...); `reach`: the bearer's reach (feet) | no |
| `reachLeft` | the mover | the bearer (whose reach it left) | `movementAction`: how it moves (walk, fly...); `reach`: the bearer's reach (feet) | no |
| `reactionOffers` | the creature the trigger comes from (the attacker, the mover, the caster) | the creature the trigger was done to (none for a cast) | `reaction`: the trigger (isHit, isAttacked, isMoved...); `triggerType`: midi's trigger type; `eventId`: the event it answers; `usedReaction`: the reactor has used its reaction; `cause`: what asked for an opportunity attack; `offers`: the offered reactions (changed by the action) | no |
| `roll.postResult` | the use's user, else the roller | the roll's target (an attack's); the roller when the use is another's (a save against a spell) | `kind`: attack, save, check, skill, tool, damage, death, concentration; `ability`: the ability; `skill`: the skill; `tool`: the tool; `against`: the effect a save or check is against: `{ effect, name, statuses, origin }` (origin: whose item made it) | for a use's roll |
| `roll.preResult` | the use's user, else the roller | the roll's target (an attack's); the roller when the use is another's (a save against a spell) | `kind`: attack, save, check, skill, tool, damage, death, concentration; `ability`: the ability; `skill`: the skill; `tool`: the tool; `against`: the effect a save or check is against: `{ effect, name, statuses, origin }` (origin: whose item made it) | for a use's roll |
| `roll.preRoll` | the use's user, else the roller | the roll's target (an attack's); the roller when the use is another's (a save against a spell) | `kind`: attack, save, check, skill, tool, damage, death, concentration; `ability`: the ability; `skill`: the skill; `tool`: the tool; `against`: the effect a save or check is against: `{ effect, name, statuses, origin }` (origin: whose item made it) | for a use's roll |
| `roundStart` | — | each combatant in turn | — | no |
| `saveFailed` | the use's user | the bearer (the creature it is done to) | `total`: the save total; `dc`: the DC; `saved`: whether it saved; `critical`: a natural 20; `fumble`: a natural 1; `roll`: the save roll | yes |
| `saveRequested` | the use's user | the bearer (the creature it is done to) | `dc`: the save's DC; `kind`: save or check | yes |
| `saveSucceeded` | the use's user | the bearer (the creature it is done to) | `total`: the save total; `dc`: the DC; `saved`: whether it saved; `critical`: a natural 20; `fumble`: a natural 1; `roll`: the save roll | yes |
| `spaceEntered` | the mover | the creature whose space it entered | `movementAction`: how it moves (walk, fly...) | no |
| `spendingReaction` | the creature spending it | — | `cancel`: a function: the reaction isn't spent | no |
| `started` | — | the effect's bearer | `effect`: the effect | no |
| `targeted` | the use's user | the bearer (the creature it is done to) | — | yes |
| `turnEnd` | — | the creature whose turn it is | — | no |
| `turnStart` | — | the creature whose turn it is | — | no |
| `use.attack` | the use's user | — | — | yes |
| `use.completed` | the use's user | — | — | yes |
| `use.configure` | the use's user | — | `usage`: dnd5e's usage config (afterDialog when casting) | yes |
| `use.damageRoll` | the use's user | — | — | yes |
| `use.damageRolled` | the use's user | — | — | yes |
| `use.effects` | the use's user | — | — | yes |
| `use.end` | the use's user | — | — | yes |
| `use.hit` | the use's user | — | — | yes |
| `use.missed` | the use's user | — | — | yes |
| `use.saves` | the use's user | — | — | yes |
| `use.target.each` | the use's user | the target this step is about | — | yes |
| `use.target.hit` | the use's user | the target this step is about | — | yes |
| `use.target.missed` | the use's user | the target this step is about | — | yes |
| `use.target.saveFailed` | the use's user | the target this step is about | — | yes |
| `use.target.saveSucceeded` | the use's user | the target this step is about | — | yes |
| `use.targeted` | the use's user | — | — | yes |
<!-- event-fields:end -->

## 5. Actions

Each action's parameters, defaults, where it can act and its branches: the [Action reference](midi-next-Action-Reference).

Looking for `offer` or `choose`? They are parts of the rule, not actions: [section 7](#7-offers-costs-limits-and-choices).

| Action | Does |
|---|---|
| [`abort`](midi-next-Action-Reference#abort) | Stop the use before anything is spent (`use.configure`); at `spendingReaction`, the reaction isn't spent; at `leavesDistance`, the move stops |
| [`act`](midi-next-Action-Reference#act) | The rule's creature takes a generic action (Hide, Search, Dash, Disengage...), carried out the way the GM chose for it |
| [`actionSave`](midi-next-Action-Reference#actionsave) | What an OverTime `actionSave=` becomes: the bearer repeats the effect's save by spending its action. Written by the conversion, not by hand |
| [`ask`](midi-next-Action-Reference#ask) | Ask the player at that point in the actions; the answer is `choices.<id>` |
| [`bonus`](midi-next-Action-Reference#bonus) | Add to, reroll, replace, give advantage to, or decide a roll as it is made; at roll events, a row in the roll bonus prompt |
| [`change`](midi-next-Action-Reference#change) | Change the use: activation, range, duration, components, school, spell level, save DC, damage type, damage die |
| [`check`](midi-next-Action-Reference#check) | An ability or skill check against a DC; `ifPassed` / `ifFailed` on the result (an activity's own check: `use`) |
| [`count`](midi-next-Action-Reference#count) | OverTime's save and fail counts: end the effect, or make it permanent, after so many |
| [`counter`](midi-next-Action-Reference#counter) | Add to or set a count kept on the rule's effect, the use's area, or the creature for a turn or round (`counts.<name>`) |
| [`cover`](midi-next-Action-Reference#cover) | The target's cover from this use (`level`), or the cover the use ignores (Sacred Flame) |
| [`damage`](midi-next-Action-Reference#damage) | Damage: added to the use's damage, an effect's damage each turn, or dealt at once. `as` keeps the total as `@rolls.<as>` |
| [`damageChange`](midi-next-Action-Reference#damagechange) | Change damage about to be taken (extra, flat, percent, multiplier, a floor; by type) |
| [`designate`](midi-next-Action-Reference#designate) | At `use.configure`: a choice's creatures become the use's chosen ones |
| [`drop`](midi-next-Action-Reference#drop) | The creatures drop items (a choice's answer): unequipped, or on the ground with Midi QOL World (Command, Fear) |
| [`effect`](midi-next-Action-Reference#effect) | Apply or remove a status, an item's effect, what the item applied, `event.effect`, or effects by a filter (dispel) |
| [`enchant`](midi-next-Action-Reference#enchant) | Put an enchant activity's enchantment on one of the holder's items, or take it off |
| [`end`](midi-next-Action-Reference#end) | End the effect holding the rule; at an area's event, end that area |
| [`fails`](midi-next-Action-Reference#fails) | Make a use fail, its consumption handed back: the rule's own, or the one a reaction answers (Counterspell) |
| [`grantAttacks`](midi-next-Action-Reference#grantattacks) | Grant extra attacks this turn |
| [`heal`](midi-next-Action-Reference#heal) | Healing: added to the use's, or healed at once |
| [`macro`](midi-next-Action-Reference#macro) | Run a macro when nothing else says it: [OnUseToRules](https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md) |
| [`modifier`](midi-next-Action-Reference#modifier) | Advantage, disadvantage, auto-success, minimums, criticals on rolls, before they are made |
| [`move`](midi-next-Action-Reference#move) | Push, pull, slide; place inside, beside or outside |
| [`moveArea`](midi-next-Action-Reference#movearea) | The user moves the area the item placed (Moonbeam) |
| [`opportunityAttack`](midi-next-Action-Reference#opportunityattack) | Offer the holder's opportunity attack against the event's `source` (the mover, the attacker) |
| [`perception`](midi-next-Action-Reference#perception) | Whether a creature gains from being Invisible in this use (Shining Smite) |
| [`reactionOffers`](midi-next-Action-Reference#reactionoffers) | Change what the holder's reaction prompt offers (War Caster) |
| [`restore`](midi-next-Action-Reference#restore) | Regain spell slots (Arcane Recovery) or an item's or activity's uses |
| [`retarget`](midi-next-Action-Reference#retarget) | Redirect an attack (Sanctuary) |
| [`roll`](midi-next-Action-Reference#roll) | Roll a value and keep it as `rolls.<as>` |
| [`save`](midi-next-Action-Reference#save) | A save against a DC, or the save that applied the effect; `ifSaved` / `ifFailed` on the result (an activity's own save: `use`) |
| [`search`](midi-next-Action-Reference#search) | A search with no check: what the creature's passive scores find is revealed (the Search action itself is `act`) |
| [`show`](midi-next-Action-Reference#show) | Hide or show tokens from players (with Midi QOL World, an object's scene documents too) |
| [`table`](midi-next-Action-Reference#table) | Draw from a table; the row's actions run |
| [`tell`](midi-next-Action-Reference#tell) | A chat message to the owners of `to`'s creatures and the GMs, the GMs only, or everyone, with expressions filled in and an optional journal page (Detect Evil and Good) |
| [`transfer`](midi-next-Action-Reference#transfer) | Pass damage about to be taken to someone else or a pool (Warding Bond, Arcane Ward) |
| [`update`](midi-next-Action-Reference#update) | Set one stored field of an actor or its token (Spare the Dying's death saves) |
| [`use`](midi-next-Action-Reference#use) | Use an activity: its own card, rolls and effects (an activity's own save or check); at an area's event, on the creature in it; `place: "area"` for a trap's burst |

With **Midi QOL World**, a scene object's rules also have `door`, `examine`, `objectState`, `sound`, `texture` and
`trap`, and `show` hides or shows the scene's documents: [Midi QOL World's object actions](midi-next-Action-Reference#5-midi-qol-worlds-object-actions-7).

Modules add their own actions (`MidiQOL.entries.registerAction`); they appear in the editor beside midi's.

## 6. Conditions

`if` (on a rule, or on any action) is a midi condition: the same expressions as activity use conditions, with one
difference: **in a rule no creature's data is at the top level; every creature is named** (`self.attributes.hp.value`,
never a bare `attributes.hp.value`). An action's formula reads the same data: `x` in a condition is `@x` in a formula
(`@self.prof`, `@origin.dc`, `@rolls.<as>`). The names:

| Name | Is |
|---|---|
| `self` | the creature that has the rule |
| `source` | who does what the event is about: the attacker, the caster, the mover, the creature taking an action, whoever applied a condition, the creature that placed an area. Absent where the event has none: outside a use, only events that name one give it ([the table](#who-is-who-and-what-each-event-gives)) |
| `target` | who it is done to, or happens to: the attacked or damaged creature, the creature in an area, the bearer at its turn or when it gains a condition. Absent where the event has none |
| `origin` | the creature whose use applied the rule's effect |
| `near` | a `near` rule's creature, the one beside the holder |
| `event` | the event's own fields (`event.kind`, `event.total`, `event.status`...): each event's are in [the table](#who-is-who-and-what-each-event-gives). A save or check a rule or an over-time effect makes has `event.against` at `roll.preRoll`, `roll.preResult` and `roll.postResult`: the effect it is for (`effect`, `name`, `statuses`, `origin`: the creature whose item made it) |
| `event.reaction` | at `reactionOffers`, the trigger (`isHit`, `isAttacked`, `isMoved`...). An activity's reaction condition keeps the bare `reaction` |
| `use`, `targets`, `outcomes` | the use (`activity`, `item`, `actor`, `token`, `spellLevel`, `targets`...), its targets, and each target's outcome: only at an event that is part of a use. The use's midi Workflow itself is `workflow` |
| `tags.use`, `tags.result`, `tags.target` | facts about the use, its result and the target: `tags.use.kind`, `tags.use.attack`, `tags.use.hasDamage`, `tags.target.sizeRank`, `tags.target.statuses`, `tags.target.fromSource`... `tags.use.*` and `tags.result.*` are there only in a use; `tags.target.*` read the event's target with or without one |
| `taken.<type>`, `taken.total` | damage taken in this event |
| `takenSinceTurn.<type>`, `.total` | damage taken since the creature's last turn started |
| `counts.<name>` | the `counter` action's counts: the creature's for this turn or round, the event's area's and this rule's on its effect |
| `entry.counts` | this rule's own counts on its effect |
| `origin.dc`, `origin.spellLevel`, `origin.item`, `origin.activity` | on a rule on an applied effect: the use that applied it (`effect.origin` is what applied it, by uuid) |
| `choices.<id>` | answers to `choose` / `ask`; at an event about one target, an `allocate` answer reads as that target's share |
| `combat` | the started combat, else null: `!combat` is out of combat |
| `isA(creature?, ...types)` | whether a creature is any of these types, subtypes or species; with no creature named first, the condition's `target`: `isA('dragon')`, `isA(source, 'undead')` |
| `hasEffect(creature, ref)` | the creature has an effect from an item (by identifier) or a copy of an item effect (by id): [Rule techniques](midi-next-Rule-Techniques#identifiers-and-ids-never-names) |
| `canSee(a, b)`, `seesPoint(creature, point)` | sight by midi's senses, walls and darkness; `canSee` takes tokens, uuids, actors or the creature views (`canSee(target, source)`) |
| `nearby({ within, of, filter, wallsBlock })` | the creatures within `within` feet of `of` (default: a `near` rule's `near`, else the rule's holder) that pass `filter` (a function of the actor); `wallsBlock: true` leaves out those a wall that blocks movement separates from it |
| `bearing(creature, other)` | where `other` is from `creature`: `{ distance, units, heading, point }` (heading in degrees clockwise from north; point the nearest of 8 compass points); as text `"20 ft north-east"` |
| `held(creature)` | the ids of the items in the creature's hands |
| `self.economy` | `used` and `left` (`action`, `bonus`, `reaction`), `movement` |
| `config.<key>` | the item's settings (`flags.midi-qol.configSpec`); where a rule names an activity, an effect or a status, `"@config.<key>"` names the one the setting holds |
| `rolls.<as>` | totals kept by a `roll` or `damage` action's `as` |

`source`, `target`, `self`, `origin` and `near` are creature views: `.actor`, `.token`, `.uuid`, `.isSelf`, `.isAlly`
(the same disposition as `self`), `.isSeen` (`self` sees it), `.seesYou`, `.distance` (from `self`), `.kinds`,
`.sizeRank`. `creature` is not a name any more: a mover, an area's creature or a near rule's creature is the event's
`source`, its `target` or `near`.

Each view also has that creature's whole roll data (`self.attributes.hp.value`, `source.abilities.str.mod`,
`target.details.cr`, `@origin.prof`) and `.name`, `.system`, `.items`, `.equippedItems`, `.identifiedItems` and
`.effects` (each `{ name, origin, statuses }`); helpers that take a creature want `self`, `target` or `source`.

Nothing of a creature is at the top level of a rule's data: a roll data key (`attributes`, `abilities`, `prof`,
`details`, `flags`, `name`...), `items`, `equippedItems`, `identifiedItems`, `tokenUuid`, `tokenId`, `actorUuid` or
`actor` written bare is an error. The name is nothing there (undefined in a condition, 0 in a formula); the rule still
runs, and midi reports it once a session when the rule first comes up, with a console error and a notification naming
the item or effect, the rule and what to write (`self.<name>`; `source.uuid` for `tokenUuid`, `source.actor.uuid` for
`actorUuid`). `MidiQOL.entries.problems(rules)` lists the same. What is bare in a rule is the use's (`use`, `item`: the
item used, absent with no use, `activity`, `mod`, `scaling`, `workflow`, `tags`, `outcome`, `outcomes`, `targets`...),
the rule's and the event's (`event`, `rolls`, `taken`, `takenSinceTurn`, `counts`, `choices`, `config`, `entry`,
`effect`, `stackCount`, `combat`), the globals (`worldTime`, `CONFIG`, `CONST`) and the helper functions.
`entry.item` is the rule's own item (the shape of `item`), with or without a use; `entry.self` the document holding
the rule.

Not rules, so unchanged: a flag's condition, an activity's use or target condition and an OverTime flag's spec keep
the user's (or bearer's) roll data at the top level. The formulas of an activity a rule uses are dnd5e's, with that
activity's roll data; an applied effect's change values are DAE's.

Names conditions read before midi-next still work in other modules' items, with a deprecation warning each, until
14.22.0; the condition editor marks them. Use instead: `target.raceOrType` / `.typeOrRace` / `.kinds` (for the
top-level `raceOrType`, `typeOrRace`, `kinds`), `target.uuid` / `target.token.id` / `target.actor.uuid` / `target.actor.id`
(`targetUuid`, `targetId`, `targetActorUuid`, `targetActorId`), `source.*` (`actor.raceOrType`, `actor.typeOrRace`,
`actor.kinds`, `actor.sizeRank`, `isCombatTurn`), `tags.relation.canSee` / `.canSense` (the data `canSee`, `canSense`:
`canSee(a, b)` is the helper), `event.kind === 'concentration'` / `'death'` (`isConcentrationCheck`, `isDeathSave`: a
roll's conditions get `event.kind` even outside a rule), `combat.round` / `combat.turn` (`combatRound`, `combatTurn`,
`combatTime`), `tags.use.attack` / `.hasDamage` / `.hasSave` / `.rollsDamage` (`hasAttack`, `hasDamage`, `hasSave`,
`shouldRollDamage`), `workflow` (`w`), `tags.use.statuses.has('prone')` (`riderStatuses.prone`: the statuses the use's
effects apply, with their riders).

Formulas take the same names with `@`: `@origin.dc`, `@taken.necrotic`, `@choices.element`, `@counts.destroyed`.

## 7. Offers, costs, limits and choices

These are parts of the rule itself, beside `on`, `who` and `if`: they decide whether and how the rule is taken,
before its actions run.

### Offer: how the rule is taken

| `offer` | The rule |
|---|---|
| `"always"` (or left out) | runs whenever its event happens and its `who`, `if` and `limit` allow |
| `"ask"` | is offered: the player is asked whether to use it (Lucky, Menacing Attack); at a roll event it is a row in the roll bonus prompt, except a `roll.preRoll` rule's `modifier` (advantage...), asked before the d20 is rolled (Hunter's Mark) |
| `"reaction"` | is in the reaction prompt, and taking it spends the reaction (Song of Defense) |
| `"toggle"` | is a switch on the sheet's Toggles control: while on, it runs every time (a stance) |
| `"casting"` | is a checkbox in dnd5e's casting dialog, chosen as the spell is cast and run at its own event (metamagic) |

### Paying and limits

| Field | Meaning |
|---|---|
| `activity` | The item's activity spent when the rule is taken: its uses, resources, a Bonus Action activation's bonus action, a spell's slot (the lowest left; a `bonus` action with `chooseSlot: true` lets the prompt pick the slot, `@bonus.scaling` its level) |
| `cost` | Uses taken from other items, by identifier, in order: `{ amount: 2, from: ["metamagic-adept", "font-of-magic"], label: "Sorcery Points" }`. `amount` may be a formula |
| `limit` | `{ per: "turn" \| "round" \| "combat" \| "use" \| "effect" \| "day" \| "total", max: 1 }`: how often it can happen. Counted on its creature (an object's rules: on the object); `day` is a day of game time |
| `group` | A name shared by rules that compete: one use takes at most `groupLimit` of them (Battle Master manoeuvres, metamagic: one per spell) |
| `groupLimit` | How many of the group one use may take (default 1): a number or a condition; the largest among the rules on offer counts |
| `stacks` | `true`: this rule doesn't count against its group |

### Choose: a choice made as the rule is taken

`choose` asks the player once, as the rule is taken; the answer is `choices.<id>` in conditions and `@choices.<id>`
in formulas for the rule's actions, and is remembered for next time. A **kind** is a ready-made choice; the other
fields adjust it or spell a choice out.

| `kind` | Asks for |
|---|---|
| `option` | one of the listed `options` (`[{ value: "fire", label: "Fire" }, …]`, or plain strings) |
| `damageType`, `ability`, `skill`, `creatureType` | one of dnd5e's damage types, abilities, skills or creature types (narrowed with `options` or `filter`) |
| `conditions` | conditions (statuses) as ticked boxes: those in `from` that the creatures have (all of dnd5e's when `from` is absent) |
| `targets` | some of the use's targets (`min`, `max`) |
| `items` | a creature's items, filtered by `filter` (a condition on `item`); `selected` ticks some to start, and they are taken on a time-out (Command's Drop) |
| `number` | a number between `min` and `max` |
| `allocate` | shares of a `total` among the targets: `each` is a target's starting share (a formula with `@target`), `upTo: true` allows less than the total. At an event about one target, `choices.<id>` reads as that target's share (Mass Heal) |

| Field | Meaning |
|---|---|
| `label` | the question |
| `source`, `table` | where the options come from, when no kind says: `list` (the `options`), `config` (a `CONFIG.DND5E` table named by `table`), `statuses`, `targets`, `effects`, `items`, `partTypes` (the activity's damage part's types) |
| `options` | the options for `list` / `option` |
| `multi` | ticked boxes: the answer is a list |
| `filter`, `selected` | conditions on each option (`option` in scope): which are offered, which start ticked |
| `min`, `max` | how many may be picked (`targets`, `items`, `multi`), or the range of a `number`; `max` may be a formula |
| `from` | for `conditions`: the statuses that may be chosen |
| `total`, `each`, `upTo` | for `allocate`, above |
| `ask: "subject"` | the creature the choice is about answers (through its owner), not the user |
| `keep: { per: "turn" \| "round" }` | the answer and its payment last until the end of the turn or round: the rule is taken again by itself, already paid for |
| `if` | ask only when this condition holds |

Every answer is remembered and offered first next time; "Choose this automatically next time" skips the question.
A module adds sources and kinds: `MidiQOL.choices.registerSource` / `registerKind`. An activity can declare choices
of its own (`midiChoices`, asked in the use's `Choices` step before any roll) with the same fields.

## 8. Rules from a module: registered rules and overlays

A module or world can automate items it doesn't own, with nothing written to them:

```js
MidiQOL.rules.register("my-module", {
  identifier: "dragon-slayer-longsword", rules: "2024",
  entries: [{ id: "dragon-slayer", on: "use.target.hit", if: "isA(target, 'dragon')",
              do: [{ type: "damage", formula: "3d6", to: "target" }] }],
  effects: [{ match: { id: "<the effect's id>" }, entries: [/* the effect's rules */] }],
  activities: [{ match: { type: "save" }, entries: [/* an activity's rules */] }]
});
```

Every item with that identifier (and ruleset) gets the rules: its own rules, its activities' by `match`, and its
effects' by `match`, wherever the effect is applied. Match an effect by `id`: an applied copy has an id of its own and
still matches its source effect's id, and names change with translation. An item that has rules of its own keeps them.

An **overlay** is the same as an item in a compendium (`flags.midi-qol.overlay: { identifier, rules, version }`): its
rules, plus any activities and effects the base item lacks, which midi adds once, recorded by a marker enchantment
(delete it to undo). Midi QOL Content's overlays automate many SRD items this way. When several sources match one item,
the GM's priorities in the Rule Sources setting decide which one stands. An item's sheet can turn overlays off.

## 9. Checking a rule

- The rules editor's sentences read the rule back in words. If the sentence is wrong, the rule is wrong.
- `MidiQOL.entries.of(item)`: every rule an item has, with its source (its own, an overlay's, a module's).
- `MidiQOL.entries.problems(document)`: rules the schema can't hold (an unknown action, a bad field).
- `MidiQOL.entries.listening(actor)`: which of a creature's items and effects answer which events.
