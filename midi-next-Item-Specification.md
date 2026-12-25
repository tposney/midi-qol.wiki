# midi-next: item specification

What an item can say as data, and how that data is read as sentences. How to write one:
[Authoring and overlays](midi-next-Authoring-and-Overlays). Start: [midi-next](midi-next).

## The idea

An item's behaviour has two parts.

1. **What it does when used** is the dnd5e activity: its roll, targets, damage, effects. midi reads it as a
   sentence and edits it in place. Nothing is kept in a parallel format.
2. **What else it does** (at other times, to other creatures, under conditions) is a list of **entries**: midi's
   data, stored on the item, its activities and its effects.

With [Midi QOL Editor](https://github.com/tposney/midi-qol-editor) both are shown in one window, as sentences, a form,
or JSON; with midi-qol alone, rules are edited on each sheet and the activity on dnd5e's sheet
([where you edit](midi-next-Authoring-and-Overlays#where-you-edit)). dnd5e's sheets, DAE and other modules see the same
item.

## Entries (rules)

An entry, or rule, says: *when* something happens, *for whom*, *if* a condition holds, within a *limit*, *do* these
actions. What rules can do, with many worked examples: [Rules](midi-next-Rules).

| Home | Stored at | Acts for (the default `who`) |
|---|---|---|
| an activity | the activity's `flags.midi-qol.entries` | uses of that activity |
| an item | `flags.midi-qol.entries` | uses of the item (`who: { is: "self" }`: any use by its owner) |
| an enchantment | `flags.midi-qol.entries` on it | as the enchanted item's own, while it lasts |
| an effect | `flags.midi-qol.entries` | the creature that has the effect (the bearer) |
| an actor | `flags.midi-qol.entries` | the creature itself |
| a world object | its module's field (Midi QOL World) | the creature acting on it |
| a rule or overlay | registered, or an overlay item | items matched by identifier |

```ts
interface Entry {
  id: string;
  on: string | string[];        // the event(s)
  who?: { is: "this" | "self" | "origin" } | { is: "near", within: number | "reach", of: "self" | "origin", filter?: string };
  if?: string;                  // a condition
  offer?: "always" | "ask" | "reaction" | "toggle" | "casting";
  activity?: string;            // the item's activity spent when taken
  cost?: { amount: number | string, from: string[] };
  choose?: {...};               // ask for targets or a value first
  limit?: { per: "turn" | "round" | "combat" | "use" | "effect" | "day" | "total", max?: number };
  group?: string;               // one per group per use ("metamagic"); groupLimit: how many
  do: Action[];                 // { type, ...fields }; each may have its own `if`, and branches (`then` / `else`; a save `ifSaved` / `ifFailed`...)
}
```

Ensnaring Strike's effect, on the creature it restrains:

```js
[
  {
    id: "vines",
    on: "turnStart",
    do: [
      {
        type: "damage",
        formula: "(@origin.spellLevel)d6",
        damageType: "piercing",
        label: "Ensnaring Strike"
      }
    ]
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

On an `action` rule, `who` says who may take the action, and a list means any of them: here the restrained creature
itself (`self`), or a creature that can reach it (`near`, measured from `self`, within the helper's own melee reach).
Whoever takes it spends their action and rolls the check.

Careful Spell, on the feature, offered in the casting dialog for any spell its owner casts:

```js
{
  id: "careful",
  on: "use.saves",
  who: { is: "self" },
  if: "tags.use.kind === 'spell'",
  offer: "casting",
  group: "metamagic",
  label: "Careful Spell",
  cost: { amount: 1, from: ["metamagic-adept", "font-of-magic"] },
  choose: { kind: "targets", max: "max(1, @self.abilities.cha.mod)", label: "Careful Spell: protected creatures" },
  do: [
    { type: "modifier", mode: "success", rolls: "save", to: "choices.careful" },
    {
      type: "damageChange",
      stage: "complete",
      multiplier: 0,
      to: "choices.careful",
      if: "use.activity.damage?.onSave === 'half'"
    }
  ]
}
```

### Events (58)

| Group | Events |
|---|---|
| A use, as a whole | `use.configure`, `use.targeted`, `use.attack`, `use.hit`, `use.missed`, `use.damageRoll`, `use.damageRolled`, `use.saves`, `use.effects`, `use.end`, `use.completed` |
| A use, per target | `use.target.each`, `use.target.hit`, `use.target.missed`, `use.target.saveFailed`, `use.target.saveSucceeded` |
| What happens to a creature | `targeted`, `attacked`, `hit`, `missed`, `damaging`, `damaged`, `healing`, `bloodied`, `droppedToZero`, `dies`, `gainsCondition`, `saveRequested`, `saveFailed`, `saveSucceeded` |
| What it does | `attacks`, `casts`, `dealsDamage`, `spendingReaction` |
| Rolls | `roll.preRoll`, `roll.preResult`, `roll.postResult` |
| Time | `turnStart`, `turnEnd`, `roundStart`, `originTurnStart`, `originTurnEnd` |
| Movement | `moves`, `reachEntered`, `reachLeft`, `entersSpace`, `spaceEntered`, `entersDistance`, `leavesDistance` |
| Questions midi asks | `cover`, `perception` |
| Areas | `area.ended`, `area.cover` (with `area.entered`, `area.left`, `area.moved`, `area.turnStart`, `area.turnEnd` on an activity that places an area) |
| Others | `started`, `ended` (the effect starts, ends), `action` (a button of the entry's own, on the sheet and card), `reactionOffers`, `overtime.actionRoll` |

### Actions (38)

| Group | Actions |
|---|---|
| Damage and healing | `damage`, `heal`, `damageChange` (reduce, multiply, by type), `transfer` (to someone else) |
| Rolls | `bonus`, `modifier` (advantage, success, and the rest), `roll` (dice later actions test), `table`, `ask` (a question after earlier actions) |
| Saves and checks | `save` (`ifSaved` / `ifFailed`), `check` (`ifPassed` / `ifFailed`), `actionSave` |
| Other activities | `use` (another activity, on chosen or nearby creatures, chaining; an activity's own save or check), `grantAttacks`, `opportunityAttack`, `reactionOffers` |
| Effects | `effect` (apply or remove, a condition included), `end` (this effect) |
| The use itself | `change` (range, duration, components, save DC, spell level, damage type or die), `retarget`, `fails`, `abort`, `designate` (a choice's creatures are the chosen ones) |
| Position and areas | `move` (push, pull, into or beside a creature), `moveArea` |
| Actions, hiding and items | `act` (take a generic action: Hide, Search, Dash...), `search`, `show` (tokens hidden from or shown to players), `drop` (the subject drops chosen items), `enchant` |
| Rules answers | `cover`, `perception` |
| Resources and state | `restore` (spell slots, item or activity uses), `count`, `counter` (a count on the effect, the use's area, or the creature for a turn or round), `update` (one stored field of an actor or token) |
| Telling the player | `tell` (text with values filled in and a journal page, to the creature's owners and the GMs, the GMs only, or everyone) |
| Code | `macro`, for what data can't say |

### The other fields

- **Who** (`who`): uses of this item, any use by its owner, the bearer of the effect, the caster who applied it, or
  anyone within a distance or reach of either.
- **Conditions** (`if`): expressions over `tags.*`, `event.*`, `use.*`, `targets`, `choices.<id>`, `counts.<name>`,
  `taken.<type>` / `takenSinceTurn.<type>` and `origin.*` (whoever applied the effect, and that use: `dc`, `spellLevel`), with helpers such as
  `nearby(...)` (optionally not through walls), `canSee(a, b)` and `bearing(a, b)`. Formulas read the same through `@origin.spellLevel`,
  `@origin.dc`.
- **Tags** (50): named facts about a use, its targets and its results: `use.kind`, `use.spellLevel`, `use.mastery`, `use.projectile`,
  `target.size`, `target.cover`, `target.bloodied`, `target.charge`, `relation.distance`, `result.hit`,
  `result.critical`… A module registers more.
- **Offers** (`offer`): always, ask the player, costs the reaction, a toggle on the sheet, or a choice in the casting dialog. Asked offers go into
  the one prompt, and can carry controls of their own (which dice to reroll).
- **Limits and costs**: once per turn, round, use, effect, day or in total; one of a group per use; a cost in uses or resources.
- **Choices** (`choose`, and an activity's own choices): a damage type, an option, an ability, targets, conditions
  the target has, a creature's items, an allocation among targets; asked of the user, or of the creature the choice is
  about (`ask: "subject"`). Answers are remembered and offered first. Sources and kinds of choice are a registry
  (`MidiQOL.choices`).
- **Settings** (`flags.midi-qol.configSpec`): values the owner sets on the item, read by its rules as `config.<key>`;
  `byCreature` gives a creature's own default. A setting can hold one of the item's activities or effects, which a rule
  then names as `"@config.<key>"`; settings in a scope are kept apart, for the rules that name the scope.
- **State**: counters kept on the effect (`flags.midi-qol.entryState`).

## Sentences

Rules read as sentences everywhere. In Midi QOL Editor's item view the activity does too, and every changeable part
is a chip that opens only that part.

An activity:

> **When used** (an action), **target** ⟨one creature⟩ within ⟨60 ft⟩, who makes a ⟨Wisdom⟩ save against ⟨your spell DC⟩.
> **If it fails:** deal ⟨1d8⟩ ⟨necrotic⟩ damage · ⟨+ effect⟩   **If it succeeds:** ⟨nothing⟩

An effect's entries:

> On the effect **Ensnared** (acts for whoever has it)
> When ⟨the bearer's turn starts⟩ deal ⟨(caster's spell level)d6 piercing⟩ to ⟨the bearer⟩
> A button ⟨Break free (Athletics)⟩ for ⟨the bearer, or anyone who can reach the bearer⟩:
> roll ⟨Strength (Athletics) against the caster's save DC⟩ · on a success: ⟨end this effect⟩

- **The first is not an entry**: it is the dnd5e activity read as a sentence. Choosing the roll (attack, save,
  check, damage, healing, nothing rolled) makes or converts the activity underneath.
- **Targeting is a preset**: one creature, several, yourself, touch, an area at a point, a cone or line from you, an
  emanation that moves with you, a lingering area. It writes dnd5e's own target, range and template fields.
- **Outcomes are branches** (on a hit, on a miss, if it fails, if it succeeds). What an author adds to a branch is
  an ordinary entry on that activity, on the branch's per-target event.
- **Three views, one stored form.** Sentences, Form and JSON save the same data. A value a view can't show is kept
  and shown as "custom", never rewritten.
- **Macros read as phrases.** "run ⟨the item's macro⟩" is an action; existing onUse macros are shown and edited as
  phrases. Automation that is code in another module (CAT, CPR) is described in the same window.

## Other parts of an item that are data

| What | Was | Now |
|---|---|---|
| Repeating effects | an `OverTime` string | still accepted; read as entries, shown as sentences |
| Trigger Activity | fields on the activity | read as an entry on `use.completed`; shown as the card's "Then…" line; targets may be creatures near the target, chaining |
| Who can be targeted | a macro or target confirmation | the activity's *Target Condition* ("if it is undead"), applied to chosen targets, areas, ranges and confirmation |
| An area's behaviour | region behaviours set by hand or a macro | the activity's region settings: rules for entering, leaving, turn start and turn end; a barrier with real walls; a side that affects those near it |
| Moving an area | a macro | the `moveArea` action (Moonbeam, Cloud of Daggers) |
| A creature inside another | a macro | an effect flagged `flags.midi-qol.inside`; `move` with `place: "inside"` or `"beside"` |
| Choices before a use | a dialog in a macro | the activity's choices |
| A step done differently | a hook or a patch | step changes on the activity (`midiSteps`) or item (`flags.midi-qol.steps`) |
| A table | a macro | the activity's table, rolled as part of the use |

## Automation for items you don't hold

- A **rule** is entries keyed by an item's identifier (with its ruleset and type), registered by code.
- An **overlay** is an item that holds only the difference from the book's item: entries, effects and activities
  the book's item lacks, and changed fields.

Either applies to every matching copy, unless something else already automates that item: **one automation per
item**. See [Authoring and overlays](midi-next-Authoring-and-Overlays).

## What data can't say

- Anything needing a calculation or a lookup no action offers: use the `macro` action for that part and keep the
  rest as data.
- A list changed in part (one damage part among several) can't be carried by an overlay's changed fields.
- The measure of coverage against the SRD has not been run; gaps found in the alpha are wanted as issues.

## Adding vocabulary

A module adds events, actions, wording, lists, presets and rule templates, so its mechanic is authored in the same
sentences: [Extending midi](midi-next-Extending#the-editors-vocabulary).
