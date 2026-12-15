# midi-next: rules

What rules can do, with worked examples. Start: [midi-next](midi-next). Moving on-use macros across:
[From on-use macros to rules](https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md). Every event and action:
[rule events](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-events.md), [rule actions](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-actions.md).

A **rule** is a few lines of data saying *when* something happens, *whose* event it is, *whether* it applies, and
*what* midi then does. midi runs it itself: no macro, no hook, nothing to install. Many automations that needed a macro
before 14.20 are now a rule or two, and the rules for every sample item in Midi QOL Content are short enough to read.

The entry editor shows each rule as a sentence ("When the bearer is hit, if the attacker is the one who applied this,
deal 1d6 necrotic damage to the target") and as a form. This guide shows them as **rule text**: short, and exactly
what you paste into a rule's text view, an effect change or a module's code.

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
| **Activity** | the activity's `midiEntries` | `this`: uses of this activity | a save with advantage for Large targets; a damage retype for one activity; an area's turn-end save |
| **Item** | `flags.midi-qol.entries` | `this`: uses of this item | a weapon's bonus damage against dragons; a feat (`who: self`) that watches every use its owner makes |
| **Effect** | `flags.midi-qol.entries` on the effect | `bearer`: the creature the effect is on | Hex on the target; Sanctuary's ward; Regeneration at turn start; the save to end a condition |
| **Enchantment** | `flags.midi-qol.entries` on the enchantment | as the enchanted item's | a spell that enchants a weapon: its rules belong to the weapon while the enchantment lasts |
| **Actor** | `flags.midi-qol.entries` on the actor | `owner`: the creature itself | creature-wide behaviour set by a module or script (there is no sheet editor for an actor's rules yet) |
| **Object** | a module's own field (Midi QOL World: `flags.midi-qol-world.interactable.entries` on a tile, door, region...) | the creature acting | a lever that opens a door; a chest's trap; an inscription to read; a pressure plate |
| **Registry / overlay** | `MidiQOL.rules.register`, or an overlay item in a compendium | as the home it names | a module automating an item it doesn't ship: matched by the item's identifier (section 8) |

An item's rules count only while it is in use (a weapon or armour equipped, an attuned item attuned). An effect's rules
count only while the effect is active. An item's effects carry their rules to whoever they are applied to: Hex's
"Hexed" effect brings its rules onto the target.

Where to edit them: with midi-qol alone, an activity's rules are on its **Rules** tab, and an item's and an effect's
in the sheet's Midi QOL settings window (header menu → Rules). dnd5e's item and container sheets also have a **Midi
rules** tab that reads the item's rules in words; clicking a rule opens it for editing, and the Midi QOL settings
button is there when another part of the settings applies. With
**[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** active they are all in its item view, one window for
the whole item ([where you edit](midi-next-Authoring-and-Overlays#where-you-edit)). Midi QOL World's objects keep
their rules in the object's own settings, or in the item view with the Editor.

## 2. A rule's parts

```js
{
  id: "hex.damage",
  on: "hit",
  who: { is: "bearer" },
  if: "source.actor?.uuid === origin.actor?.uuid",
  label: "Hex",
  do: [{ type: "damage", formula: "1d6", damageType: "necrotic", to: "target" }]
}
```

| Field | Meaning |
|---|---|
| `id` | Unique on its document. No dots in a new id: a rule's counts are stored under it |
| `on` | The event, or a list of events. Section 4 |
| `who` | Whose event: `this` (this item's/activity's uses), `self` / `owner` / `bearer` (the creature that has the rule), `origin` (the creature whose use applied the effect), or `{ is: "near", within: 5, of: "self", filter: "…" }` (a creature within 5 ft, or `"reach"`, that passes the condition). Left out: the home's default. An `action` rule may give a list: who may take it |
| `if` | A condition (section 6). Left out: always |
| `label`, `description` | What cards and prompts call it |
| `do` | The actions, run in order. Section 5. Each action may have its own `if`, and an `on` when the rule has several events |
| `offer` | How it is taken: automatically (`always`, the default), asked (`ask`), in the reaction prompt, as a sheet toggle, or in the casting dialog. Section 7 |
| `choose` | A choice the player makes as the rule is taken (a damage type, targets, items, a number, a share of a total...). Section 7 |
| `activity`, `cost` | What taking it spends: one of the item's activities (its uses, slot, action) and uses from other items. Section 7 |
| `limit` | How often it can happen: `{ per: "turn", max: 1 }`. Section 7 |
| `group`, `groupLimit`, `stacks` | Rules that compete: one use takes at most `groupLimit` (default 1) of a group, unless a rule `stacks`. Section 7 |
| `priority` | Among the rules at one event, higher runs first (default 0; equal ones in the order found) |
| `distance` | For `entersDistance` / `leavesDistance`: the distance watched, `{ within: 10, of: "origin" }` |

`offer`, `choose`, `cost`, `limit` and `group` are parts of the **rule**, not actions: they say how the rule is
taken, before any of its actions run. To ask the player something in the middle of the actions (after a failed
save, say), use the `ask` action instead.

Actions that roll (`save`, `check`, `use`) take `then` (on a success / a hit) and `else` lists of further actions.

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
    if: "(!!tags.use.attack || (tags.use.kind === 'spell' && !!event.use?.activity?.hasDamage)) && !tags.use.area",
    do: [
      {
        type: "save",
        ability: "wis",
        dc: "@entry.origin.dc",
        by: "source",
        else: [{ type: "retarget", to: "choose", orLose: true }]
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
[
  { id: "area-1", on: "area.entered", do: [{ type: "use", activity: "spirit-guardians-save" }] },
  { id: "area-2", on: "area.turnEnd", do: [{ type: "use", activity: "spirit-guardians-save" }] }
]
```

and on the save activity, the caster's alignment changes the damage type:

```js
{
  id: "necrotic",
  on: "use.configure",
  if: "/evil/i.test(details.alignment ?? '')",
  do: [{ type: "change", retype: { from: ["radiant"], to: "necrotic" } }]
}
```

`use` runs another activity of the item, with its normal card, save and damage. Rules on an activity that places an
area hear that area's events (`area.entered`, `area.left`, `area.turnStart`, `area.turnEnd`, `area.ended`).

### Regeneration that fire and acid stop (a Troll's, on its Regeneration effect)

```js
{
  id: "regeneration",
  on: "turnStart",
  label: "Regeneration",
  if: "attributes.hp.value < attributes.hp.effectiveMax && !((takenSinceTurn.fire ?? 0) > 0 || (takenSinceTurn.acid ?? 0) > 0)",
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
    do: [{ type: "save", ability: ["con"], dc: "15", then: [{ type: "end" }] }]
  }
]
```

### Damage each turn, and an action to break free (Ensnaring Strike, on the Ensnared effect)

```js
[
  {
    id: "vines",
    on: "turnStart",
    do: [{ type: "damage", formula: "(@entry.origin.spellLevel)d6", damageType: "piercing" }]
  },
  {
    id: "free",
    label: "Break free (Athletics)",
    on: "action",
    who: [{ is: "self" }, { is: "near", within: "reach", of: "self" }],
    do: [{ type: "check", ability: "str", skill: ["ath"], dc: "@entry.origin.dc", then: [{ type: "end" }] }]
  }
]
```

An `action` rule is an action a creature can take on its turn, and its `who` says who may take it; a list means any of
them. Here that is the bearer (`self`), or a creature that can reach the bearer: `near` is measured from `self`, and
`within: "reach"` is the helper's own melee reach. Whoever takes it spends their action and rolls the check.
`@entry.origin` reads the use that applied the effect: its spell level and DC.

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
    who: { is: "near", within: 5, of: "self", filter: "event.creature?.uuid !== self.actor?.uuid" },
    if: "(use.workflow?.hitTargets?.documents ?? []).some(t => t.actor?.uuid !== self.actor?.uuid)",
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
You don't type it: in the rule editor the effect action's **What** list shows the item's effects by name (and the
conditions), and storing the choice stores the effect's id. The id appears only in the rule text. A rule you write by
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
      formula: "(3 - @entry.counts.destroyed)d6kh",
      rows: [
        {
          range: [3, 6],
          label: "A duplicate is hit and destroyed",
          do: [
            { type: "retarget", to: "none" },
            { type: "state", values: { destroyed: "+1" } },
            { type: "end", if: "(entry.counts.destroyed ?? 0) >= 3" }
          ]
        }
      ]
    }
  ]
}
```

`state` keeps counts on the effect (`entry.counts`), per rule; `table` rolls and runs the matching row's actions.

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
| The bearer acting | `attacks`, `casts`, `dealsDamage`, `roll.preRoll`, `roll.preResult`, `roll.postResult`, `spendingReaction` (about to spend its reaction; `abort` keeps it) |
| Time | `turnStart`, `turnEnd`, `roundStart`, `originTurnStart`, `originTurnEnd` (the turn of whoever applied the effect) |
| The effect itself | `started`, `ended` |
| Movement | `moved`, `entersReach`, `leavesReach`, `entersSpace`, `spaceEntered`, `entersDistance`, `leavesDistance` (the creature's own move crossing the rule's `distance`; `abort` stops it there) |
| Areas | `area.entered`, `area.left`, `area.moved` (each move into or within it: `event.distance`, the feet travelled inside, teleports not counted; `event.forced`), `area.turnStart`, `area.turnEnd`, `area.ended`, `area.cover` (a use's line to a target crosses the area: a `cover` action gives that target cover from it; Wind Wall) |
| Offered | `action` (an action to take on a turn), `reactionOffers` (change what a reaction prompt offers), `overtime.actionRoll` (the bearer rolls an action save from its card) |
| Questions midi asks | `cover`, `perception` (a rule answers: Sacred Flame ignores cover; Shining Smite denies Invisible) |
| Anything else | `point:<id>` (a step of a use) and `fact:<id>` (something that happened): [FactsAndPoints](https://github.com/tposney/midi-qol/blob/midi-next/docs/FactsAndPoints-2026-12-03.md) |

`damaged` runs as soon as damage is applied, however it was applied: a use, a damage card's Apply, another module's
`applyDamage`. `event.damage` / `taken.<type>` hold what was taken. Damage or healing dealt outside a use
(`MidiQOL.applyTokenDamage`, a rule's damage dealt at once) also raises the target's `damaging` and `healing` rules, so
their `damageChange` and `transfer` apply; a creature whose damaging rules are already running is not asked again.

## 5. Actions

The full list, with every action's fields, is [rule actions](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-actions.md); the form in the entry editor shows each action's fields too.

Looking for `offer` or `choose`? They are parts of the rule, not actions: [section 7](#7-offers-costs-limits-and-choices).

| Action | Does |
|---|---|
| `damage`, `heal` | Roll and apply damage or healing (`formula`, `damageType`, `to`). In a use, added to the use's damage; outside one (a turn start, a death) dealt at once. `as` keeps the total for later rules as `@rolls.<as>` |
| `save`, `check` | Someone rolls (`ability`, `skill`, `dc`, or an `activity`'s); `then` / `else` on the result |
| `use` | Use an activity (`activity`, `item`, `to`): its own card, rolls and effects |
| `effect` | Apply or remove an effect or status (`mode`, `what`, `to`, `expiry`, `dependsOn`). Removing, `what: "event.effect"` is only the effect the event is about (`gainsCondition`'s: Protection from Evil and Good) |
| `end` | End the effect holding the rule |
| `modifier` | Advantage, disadvantage, auto-success, minimums, criticals on rolls |
| `bonus` | Add to, reroll, or change the mode of a roll as it is made |
| `damageChange` | Change damage about to be taken (flat, percent, multiplier; by type) |
| `change` | Change the use: activation, range, duration, components, spell level, damage type, damage die |
| `retarget`, `fails` | Redirect an attack; make a use or its trigger fail (Counterspell) |
| `transfer` | Pass damage taken to someone else (Warding Bond) |
| `move`, `moveArea` | Push, pull, slide, place beside; move an area |
| `opportunityAttack`, `grantAttacks` | Offer a reaction attack; grant extra attacks |
| `state`, `count`, `tally` | Keep counts on the effect or creature |
| `roll`, `table`, `ask` | Roll a value, draw from a table, ask the player (`ask` asks at that point in the actions; a rule's `choose` asks as it is taken) |
| `update` | Set one stored field of an actor (or its token) to a value or formula (Spare the Dying's death saves); refused for derived fields and a token's position |
| `drop` | The subject drops items (a choice's answer): unequipped, or put on the ground by a module such as Midi QOL World (Command, Fear) |
| `enchant`, `restoreSlots`, `hide`, `search`, `hideToken` | As named |
| `macro` | Run a macro when nothing above says it: [OnUseToRules](https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md) |
| `abort` | Stop the use before anything is spent; at `spendingReaction`, the reaction isn't spent |
| `actionSave` | The bearer can repeat an effect's save by spending its action (`dialog` at its turn start, or a `roll` card); a success ends the effect. What an OverTime `actionSave=` becomes |
| `cover`, `perception` | Answers at the `cover`, `area.cover` and `perception` events: the target's cover from this use (`level`, or the levels it `ignore`s: Sacred Flame), or whether a creature gains from being Invisible (`invisible: false`: Shining Smite) |
| `reactionOffers` | At the `reactionOffers` event: change what the bearer's reaction prompt offers (`keep`, `remove`, `add`, `replace`) |
| `designate` | At `use.configure`: a choice's creatures become the use's chosen ones (its target condition's and its area's rules'), in place of those targeted |
| `whisper` | A chat message to the GMs and the owners of `to`'s creatures (default the bearer): `text`, with `value` (an expression, edited in the condition editor) where it says `{{value}}`; other `{{ expression }}` parts are filled in; a list is one item per line (Detect Evil and Good) |

Modules add their own actions (`MidiQOL.entries.registerAction`); they appear in the editor beside midi's.

## 6. Conditions

`if` (on a rule, or on any action) is a midi condition: the same expressions as activity use conditions, with these
names besides the actor's roll data (`attributes`, `abilities`, `details`...):

| Name | Is |
|---|---|
| `self` | the creature that has the rule |
| `source` | the creature acting: the attacker, the caster |
| `target` | the target in question |
| `origin` | the creature whose use applied the effect |
| `event` | the event's own data: `event.kind`, `event.status`, `event.damage`, `event.creature`... `gainsCondition` adds `event.effect` and `event.originType` (the creature type of whoever made it); a save or check a rule or an over-time effect makes has `event.against` (the effect it is for: `statuses`, `originType`) at `roll.preRoll` |
| `tags.use`, `tags.target` | facts about the use and the target: `kind`, `attack`, `school`, `spellSlot`, `area`, `sizeRank`... |
| `taken.<type>`, `taken.total` | damage taken in this event |
| `takenSinceTurn.<type>`, `.total` | damage taken since the creature's last turn started |
| `entry.counts`, `entry.origin` | this rule's `state` counts; the use that applied its effect (`dc`, `spellLevel`) |
| `choices.<id>` | answers to `choose` / `ask` |
| `isA(creature, type)` | creature type checks |
| `hasEffect(creature, ref)` | the creature has an effect from an item (by identifier) or a copy of an item effect (by id): [Rule techniques](midi-next-Rule-Techniques#identifiers-and-ids-never-names) |
| `canSee(creature, other)`, `seesPoint(creature, point)` | sight by midi's senses, walls and darkness |
| `nearby({ within, of, filter, wallsBlock })` | the creatures within `within` feet of `of` (default the rule's creature) that pass `filter` (a function of the actor); `wallsBlock: true` leaves out those a wall that blocks movement separates from it |
| `bearing(creature, other)` | where `other` is from `creature`: `"20 ft north-east"` |
| `held(creature)` | the ids of the items in the creature's hands |
| `actor.economy` | `used` and `left` (`action`, `bonus`, `reaction`), `movement` |
| `config.<key>` | the item's settings (`flags.midi-qol.configSpec`) |
| `rolls.<as>` | totals kept by a `roll` or `damage` action's `as` |
| `targetShare` | the current target's share of an allocate choice |

`actor` is the actor's roll data, not the Actor: helpers that take a creature want `self`, `target` or `source`.

Formulas take the same names with `@`: `@entry.origin.dc`, `@taken.necrotic`, `@choices.element`.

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
| `allocate` | shares of a `total` among the targets: `each` is a target's starting share (a formula with `@target`), `upTo: true` allows less than the total; `targetShare` is a target's share in conditions and formulas (Mass Heal) |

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

- The entry editor's sentence view reads the rule back in words. If the sentence is wrong, the rule is wrong.
- `MidiQOL.entries.of(item)`: every rule an item has, with its source (its own, an overlay's, a module's).
- `MidiQOL.entries.problems(document)`: rules the schema can't hold (an unknown action, a bad field).
- `MidiQOL.entries.listening(actor)`: which of a creature's items and effects answer which events.
