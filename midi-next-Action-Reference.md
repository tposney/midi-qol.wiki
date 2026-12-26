# midi-next: action reference

Every key a rule can have, and every action midi registers, with its parameters and where it can act. The
[Rules](midi-next-Rules) page explains what rules are for, with worked examples; this page is the reference to look
things up in.

The examples are **rule text**, as on the Rules page: plain keys unquoted, text in quotes. Strict JSON, with every key
quoted, is read the same way.

## Contents

1. [A rule's keys](#1-a-rules-keys)
2. [Keys every action takes](#2-keys-every-action-takes)
3. [Words used on this page](#3-words-used-on-this-page)
4. [midi's actions (38)](#4-midis-actions-38)
5. [Midi QOL World's object actions (7)](#5-midi-qol-worlds-object-actions-7)
6. [Actions from other modules](#6-actions-from-other-modules)

## 1. A rule's keys

A rule is one object. A stored rule without a text `id` or a `do` list is not read as a rule.

```js
{ id: "hex-damage", on: "hit", who: { is: "self" }, if: "source.actor?.uuid === origin.actor?.uuid", label: "Hex",
  do: [{ type: "damage", formula: "1d6", damageType: "necrotic", to: "target" }] }
```

| Key | Type | Meaning |
|---|---|---|
| `id` | text, required | Unique among the rules of its document. A rule's counts and limits are stored under it, so a new id should have no dots |
| `on` | text, or a list of texts, required | The event, or events, the rule answers ([Rules: events](midi-next-Rules#4-events)). With several, an action can be kept to one of them by its own `on` |
| `do` | list of actions, required | What the rule does, in order ([section 2](#2-keys-every-action-takes) and on) |
| `who` | a who record, or a list of them | Whose event the rule hears ([below](#who)). Left out: its home's default. A list only on an `action` rule: who may take it |
| `if` | condition | The rule runs only when this holds ([Rules: conditions](midi-next-Rules#6-conditions)). Left out: always |
| `label` | text | What cards, prompts and the editor call the rule (an `action` rule's button, an offer's row) |
| `description` | text (or a lang key) | One line saying what it does, in the prompt that offers it (an object's use hint in Midi QOL World) |
| `offer` | `always` (default), `ask`, `reaction`, `toggle`, `casting` | How the rule is taken: by itself, asked, in the reaction prompt (spending the reaction), as a sheet toggle, or ticked in dnd5e's casting dialog ([Rules: offers](midi-next-Rules#7-offers-costs-limits-and-choices)) |
| `choose` | a choice record | A choice the player makes as the rule is taken; the answer is `choices.<id>` ([below](#choose)) |
| `activity` | an activity of the rule's item (id) | What taking the rule spends: that activity's uses, resources, action type and spell slot |
| `cost` | `{ amount, from, label }` | Uses taken from other items of the owner: `amount` (a number or formula), `from` (item identifiers, tried in order), `label` (what the uses are called; else the first item's name) |
| `limit` | `{ per, max }` | How often it can happen: `per` is `turn`, `round`, `combat`, `use`, `effect`, `day` (a day of game time) or `total`; `max` defaults to 1. Per turn and per round count only in a running combat. Counted on the rule's creature (an object's rules: on the object) |
| `group` | text | A name shared by rules that compete: one use takes at most `groupLimit` of them |
| `groupLimit` | number or condition | How many of the group one use may take (default 1); the largest among the rules on offer counts |
| `stacks` | true / false | `true`: the rule doesn't count against its group |
| `priority` | whole number | Among the rules at one event, higher runs first (default 0; equal ones in the order found) |
| `settings` | text | The settings scope the rule reads: that scope's values stand over the item's own of the same key. The editor doesn't offer it in its list of keys to add; a stored one is shown as its JSON |
| `distance` | `{ within, of }` | For `entersDistance` / `leavesDistance`: the distance watched, `within` in feet (or a formula), `of` `"origin"` (the effect's origin) or a creature's uuid |

The editor shows `on`, `if` and `do` on every rule, and the rest once they have a value. On a scene object's rules
(Midi QOL World) it doesn't offer `who`: an object's rules are about the creature using the object.

### who

| Key | Values | Meaning |
|---|---|---|
| `is` | `this` | Uses of this item or activity. The default on an activity and on an item at a use's events (`use.*`) |
| | `self` | The creature that has the rule: an item's owner (every use it makes, and what happens to it), an effect's bearer. The default on an effect and an actor, and on an item at events that aren't a use's. `owner` and `bearer` are older names read as `self` |
| | `origin` | An effect's rule: the events of the creature whose use applied the effect (its uses, its rolls), among the combat's creatures, or with no combat the viewed scene's. For that creature's turns, the effect's `originTurnStart` / `originTurnEnd` events |
| | `near` | A creature within `within` of `of`: the rule hears events about that creature |
| `within` | number (feet), formula, or `"reach"` | For `near`: how far. `"reach"` is the holder's melee reach (on an `action` rule, the reach of whoever takes it: the event's `source`) |
| `of` | `self` (default), `origin` | For `near`: measured from the rule's creature, or from the creature whose use applied its effect |
| `filter` | condition | For `near`: only creatures for which it holds (the creature is `near`: `near.actor`, `near.isAlly`, `near.distance`) |

```js
{ id: "guardian", on: "use.hit", who: { is: "near", within: 5, of: "self", filter: "near?.actor?.uuid !== self.actor?.uuid" },
  do: [{ type: "opportunityAttack" }] }
```

### choose

The same fields make up the `ask` action's choice.

| Key | Meaning |
|---|---|
| `kind` | A ready-made choice: `option`, `damageType`, `ability`, `skill`, `creatureType`, `conditions`, `targets`, `creatures`, `allies`, `enemies`, `items`, `number`, `allocate` (modules add more) |
| `label` | The question |
| `source`, `table` | Where the options come from, when no kind says: `list` (the `options`), `config` (a `CONFIG.DND5E` table named by `table`), `statuses`, `targets`, `creatures`, `partTypes`, `effects`, `items` |
| `options` | The options for `list`: plain texts, or `{ value, label }` objects (the form's text input takes `value: label`) |
| `multi` | Ticked boxes: the answer is a list |
| `radio` | One answer shown as radio buttons, every option in view (a creature's with its token image), not a drop-down |
| `filter`, `selected` | Conditions on each option: which are offered, which start ticked (and are taken when nobody answers) |
| `ask` | `"subject"`: the creature the choice is about answers, through its owner |
| `from` | For `conditions`: the statuses that may be chosen |
| `min`, `max` | How many may be picked, or the range of a `number` (`max` may be a formula) |
| `total`, `each`, `upTo` | For `allocate`: the total (a formula), each target's starting share (a formula, `@target` the target), and whether the shares may add up to less |
| `keep` | `{ per: "turn" \| "round" }`: the answer and its payment last to the end of the turn or round (a rule's `choose` only) |
| `if` | Ask only when this condition holds (a rule's `choose` only) |
| `random` | Nobody is asked: this many (a formula) of the options that pass `filter` are taken at random; one, unless several may be picked (`multi`, the creature kinds). A random creature within 60 feet: `{ kind: "creatures", random: 1, filter: "bearing(subject, token).distance <= 60" }` |

## 2. Keys every action takes

An action is `{ type, ...its parameters }`. Every action may also have:

| Key | Meaning |
|---|---|
| `type` | The registered action ([section 4](#4-midis-actions-38)). An action of a type that isn't registered is skipped with a console warning |
| `if` | A condition: the action (and its branches) runs only when it holds |
| `on` | On a rule with several events: the action runs only at this one |
| `then`, `else` | Lists of actions run on the action's result, for the actions that have one (below). `save`, `check` and `use` name theirs by the roll: `ifSaved` / `ifFailed`, `ifPassed` / `ifFailed`, `ifHit` / `ifMissed` |

`label` is a parameter of many actions (each section lists it where it is one): what the action's card, prompt or note
calls it. Left out, the name of the document holding the rule is used.

At one of a use's events about all its targets (not one target), an action with an `if` and `to: "targets"` runs once
for each target its condition holds for, as that one `target`, and its `if` is read with that target as `target`.

### then and else

An action's handler reports a result; one branch runs on a success and the other on a failure. An action with no
result runs neither.

The actions that roll name their branches by the roll:

| Action | On a success | On a failure |
|---|---|---|
| `save` | `ifSaved`: every creature saved (with `to`) | `ifFailed`: any of them failed |
| `check` | `ifPassed`: every creature passed (with `to`) | `ifFailed`: any of them failed |
| `use`, of a save activity | `ifSaved`: every subject saved | `ifFailed`: any subject failed its save |
| `use`, of a check activity | `ifPassed`: every subject passed | `ifFailed`: any subject failed its check |
| `use`, of an attack with no save | `ifHit`: it hit any subject | `ifMissed`: it hit none |

A `use` takes its branches once the triggered use has completed when run at a use event (see [`use`](#use)); a `use` of
an activity that rolls none of these takes no branch. These actions take no `then` / `else`.

The other actions with a result take `then` (success) and `else` (failure):

| Action | `then` runs when | `else` runs when |
|---|---|---|
| `ask` | the player answered | the choice was closed, or there is no use to ask in |
| `act` | the action was done | it was refused or dropped |
| `counter` | the count was added to or set | nothing was counted (no name, adding 0, or nowhere to keep it) |
| `drop` | some item was dropped | nothing was dropped |
| `grantAttacks` | the attacks were granted | the count came to 0, or there is no creature |
| `macro` | the macro ran and didn't return `false` | it returned `false` or `{ haltEffectsApplication: true }`, wasn't found, or may not run |
| `move` | someone was moved | nobody was moved |
| `opportunityAttack` | the attack (or another opportunity reaction) was taken | it wasn't |
| `reactionOffers` | the prompt's offers changed | they didn't |
| `retarget` | the attack was redirected | never |
| `search` | the search found something | it found nothing |
| `tell` | the message was sent | there was nothing to say (the text came out blank and there is no page) |
| `examine` (Midi QOL World) | the total met the lowest DC | it didn't |

A save or check with no DC or ability to roll, a `use` where no subject made its save or check, and an `examine` with
no results report nothing.

A branch key an action's type doesn't take (`then` on a `save`) never runs; the rule checker
(`MidiQOL.entries.problems`) reports it: "rule 1.do[3].then: save takes ifSaved / ifFailed".
`MidiQOL.entries.branchKeys(type)` gives the keys a type takes (every branch key with no type).

The editor offers branches on `save`, `check`, `use` (each its named ones; `use` all five), `counter`, `ask`,
`grantAttacks`, `move`, `opportunityAttack` and `retarget`. On the other actions above they still run, but the editor
shows them as JSON.

## 3. Words used on this page

- **Home**: where the rule is stored: an activity, an item, an effect, an actor, a scene object (Midi QOL World), or a
  module's registered rule or overlay ([Rules: where rules live](midi-next-Rules#1-where-rules-live)).
- **The holder**: the creature that has the rule: an item's owner, an effect's bearer. `self` names it.
- **source** and **target**: at every event, `source` is who does what the event is about (the attacker, the caster,
  the mover, the creature taking an action) and `target` who it is done to or happens to. Either is absent where the
  event has none; who they are at each event is in the Rules page's
  [table](midi-next-Rules#who-is-who-and-what-each-event-gives).
- **Use events**: the events a use raises, where an action can add to the use: `use.configure`, `use.targeted`,
  `use.attack`, `use.hit`, `use.missed`, `use.damageRoll`, `use.damageRolled`, `use.saves`, `use.effects`, `use.end`,
  `use.completed`, `use.target.hit`, `use.target.missed`, `use.target.saveFailed`, `use.target.saveSucceeded`,
  `use.target.each`, and `targeted`, `attacked`, `hit`, `missed`, `saveRequested`, `saveFailed`, `saveSucceeded`,
  `damaging`, `healing`, `damaged`, `attacks`, `casts`, `cover`, `perception`. Points (`point:*`) are not use events,
  even inside a use.
- **Area events**: `area.entered`, `area.left`, `area.turnStart`, `area.turnEnd` and `area.moved`, raised for a
  creature in the area an activity placed. `area.ended` and `area.cover` are the area's too, but are not among these.
- **Creature words**: one list of words names creatures, read the same way by every key that names one: `to`, `by`
  and `move`'s `from`.
  - `self`: the holder (an item's owner, an effect's bearer). On a `use` action at a use's events it is the holder
    too, not the use's own token.
  - `source`: who does what the event is about: the use's user, the mover, the creature taking an `action` rule, the
    creature that placed an area. At an event with no source it names nobody, with a console warning.
  - `target`: who the event is done to or happens to: the one target the event is about, the creature whose turn it
    is, the creature in an area. At an event about no single target it names nobody, with a console warning. Those are a use's events about the whole use (`use.configure`, `use.targeted`, `use.attack`,
    `use.hit`, `use.missed`, `use.damageRoll`, `use.damageRolled`, `use.saves`, `use.effects`, `use.end`,
    `use.completed`), and events outside a use that have no target.
  - `targets`, `hitTargets`, `missedTargets`, `failedSaves`, `saveTargets`: the use's creatures, as a set (all its
    targets, those its attack hit, those it missed, those that failed their save, those that made it). Where there is
    no use they name nobody, with a console warning.
  - `origin`: the creature whose use applied the rule's effect.
  - `inside`: the creatures inside the holder (swallowed, engulfed).
  - `choices.<id>`: the creatures a choice of targets picked, `<id>` naming the choice (a rule's `choose` is named
    by the rule's id).

  Each action's model offers some of these in the editor; the others can be typed. Some actions also take words of
  their own, which are not creature words: `near`, `area` and `retarget` (`use`), `anyone` (`effect`), `choose` and
  `none` (`retarget`), `pool` (`transfer`), `gm` and `all` (`tell`).

  A `near` rule's creature (the one near the holder) is the event's target, or its source where the event has no
  target; there is no word of its own for it in `to` or `by`.

  Older words are no longer read. Each warns once in the console with the word that replaces it: `attacker`,
  `event.actor`, `user` and `taker` are now `source`, `bearer` and `owner` are now `self`, and `creature` and
  `event.creature` are now `source` or `target` (who does it, who it is done to). In `to` or `by` an older word names
  nobody. In `move`'s `from` it counts as left out, so the move is
  from the source. This is about the values of `to`, `by` and `from` only: a rule's `who` is unchanged.

  Conditions follow the same names: `self`, `source`, `target` and `origin` (each with `.actor`, `.token`, `.isAlly`,
  `.isSeen`...), and a `near` rule's creature is `near` (`near.actor`, `near.isAlly`, `near.distance`). `bearer` and
  `creature` are no longer in a condition's data, nor are the event fields that were creatures (`event.creature`,
  `event.actor`, `event.token`, `event.target`...): read `source`, `target` or `self` instead.
- **The subjects**: whom an action acts on when it has no `to`: the event's target; else, in a use, the use's hit
  targets (an attack) or its targets; else the holder. The target is who the event happens to, so at `reachEntered`,
  `reachLeft` and `spaceEntered` it is the creature whose reach or space was entered, not the mover: an action meant
  for the mover names `to: "source"`.

## 4. midi's actions (38)

Alphabetical by type. Each lists its label in the editor, its parameters (beside `type`, `if`, `on` and its
branches), where it can act, and what it does elsewhere. In the tables, **Default** is what applies when the key is left
out; "editor: …" is the value a new action starts with in the editor. A key marked *needed* has no default: without it
the action does nothing.

### `abort`

**Abort the use.** Stops the use, or stops what a cancellable event is about.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `reason` | text | the label | The warning shown when the use stops |
| `label` | text | the document's name | Its name |

**Where:** at a use event, the use is marked aborted and the warning shown. Nothing is handed back, so only
`use.configure` (before anything is spent) stops it cleanly. At an event that can be cancelled and isn't a use's
(`spendingReaction`: the reaction isn't spent; `entersDistance` / `leavesDistance`: the move stops there; a point
that can be cancelled), that is cancelled. Elsewhere it does nothing.

```js
{ id: "no-casting", on: "use.configure", if: "tags.use.kind === 'spell'", do: [{ type: "abort", reason: "You can't cast spells" }] }
```

### `act`

**Take an action.** The rule's creature takes a generic action (Hide, Search, Dash, Disengage, Dodge, Help... the
catalogue: `MidiQOL.genericActions.list()`), carried out the way the GM chose for that action. Nothing more is paid: the
feature's own activity cost what it costs.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `action` | action id | | The action, as `midi-qol.hide`, `midi-qol.search`, `midi-qol.dash` |
| `to` | creature word | | What it acts on, for an action that acts on something (`target`, `self`...) |

**Where:** anywhere the rule has a creature; usually at `use.end` of a feature that grants the action (Cunning Action).

**Branches:** `then` when the action was done, `else` when it was refused (out of reach, nowhere to hide) or dropped.

```js
{ id: "cunning-hide", on: "use.end", do: [{ type: "act", action: "midi-qol.hide" }] }
```

### `actionSave`

**Action save.** What an OverTime effect's `actionSave=` becomes when midi converts it: the bearer can repeat the
effect's save by spending its action (`dialog`: asked at its turn start; `roll`: a card at its turn start whose roll is
answered at `overtime.actionRoll`, the cards cleared at its turn end); a success ends the effect. It takes a `details`
record that only the conversion writes, so it isn't written by hand: for a save as an action, write an `action` rule
with a `save` or `check` that has an `ability` and `dc`.

**Where:** on an effect, at `turnStart`, `turnEnd` and `overtime.actionRoll`. Elsewhere it does nothing.

### `ask`

**Ask the player to choose.** Asks the player at that point in the actions (a rule's `choose` asks as the rule is
taken); the answer is `choices.<id>` for the actions after it and the use's later rules.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `id` | text | *needed* (editor: `"choice"`) | The answer is read as `choices.<id>` |
| `kind`, `label`, `source`, `table`, `options`, `multi`, `filter`, `selected`, `ask`, `from`, `min`, `max`, `total`, `each`, `upTo` | | `kind: "option"` (editor: `options: []`) | The choice, as a rule's [`choose`](#choose). `label` defaults to the rule's label, else the id |

**Where:** only inside a use (at a use event, or a point of a use). Without one it asks nothing and its `else` runs.

**Branches:** `then` when answered, `else` when closed without an answer or outside a use.

```js
{ type: "ask", id: "push", kind: "option", options: [{ value: "yes", label: "Push it" }, { value: "no", label: "Leave it" }],
  then: [{ type: "move", push: 10, if: "choices.push === 'yes'" }] }
```

### `bonus`

**Roll bonus.** Changes a roll: adds to it, rerolls it, gives it advantage or disadvantage, replaces it, decides its
outcome or makes it a critical.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `kind` | `add`, `reroll`, `mode`, `replace`, `outcome`, `critical` | *needed* (editor: `add`) | What it does |
| `rolls` | list of `attack`, `damage`, `save`, `check`, `skill`, `tool`, `ac`, `init`, `deathSave`, `concentration` | all | The rolls it is for |
| `formula` | formula | editor: `"1d4"` | `add`: what is added; `replace`: the new roll |
| `damageType` | damage type | | `add` on damage: the type of what is added |
| `critical` | `double`, `never`, `force` | as the use | `add` on damage: the added dice are doubled on a critical as the use's are (`double`), never, or always (`force`) |
| `dice` | `max`, `min`, `choose`, `ones` | | `reroll`: the dice rolled at their maximum or minimum, only some (`choose`: up to `max`, those below average first or the roller's pick), or only those showing 1 |
| `max` | formula | 1 | `reroll` with `dice: "choose"`: how many dice |
| `keep` | `new`, `higher`, `lower` | `new` | `reroll`: which roll stands |
| `addFormula` | formula | | `reroll`: added to the new roll |
| `mode` | `advantage`, `disadvantage` | | `mode`: another d20, the higher or lower kept |
| `success` | true / false | | `outcome`: the roll succeeds or fails |
| `when` | `failure`, `success` | | At a roll event: offered only after a failed (or successful) roll |
| `spendIf` | `success`, `failure` | | At a roll event: its cost is spent only if the roll then succeeds (or fails) |
| `chooseSlot` | true / false | false | At a roll event, when the rule's `activity` is a spell's: the prompt picks the slot (`@bonus.scaling` its level), else the lowest left is spent |
| `label` | text | the rule's label | Its name in the prompt and on the roll |

**Where:**
- At `roll.preRoll`, `roll.preResult` and `roll.postResult`: an entry in the roll bonus prompt, offered by the rule's
  `offer` (`always` applies it, `ask` and `reaction` offer it, `toggle` while on), paid by the rule's `activity` (its
  uses, else the item's; a Bonus Action activity also spends the bonus action) and `limit`.
- At a use event: on the use's attack roll as it stands; with `rolls: ["damage"]`, or at `use.damageRolled`, on its
  damage rolls (`add` on the first damage roll only, other kinds on each); with `rolls: ["ac"]` at a target's event,
  that target's AC against this attack (`add` only); with `rolls: ["save"]` at `saveFailed` / `saveSucceeded`, the
  target's save as judged.
- Not at points, and nowhere else.

```js
{ id: "bless", on: "roll.preResult", do: [{ type: "bonus", kind: "add", formula: "1d4", rolls: ["attack", "save"] }] }
```

### `change`

**Change the use.** Changes the use's own copy of its activity or item; the item itself is untouched.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `spellLevel` | number, or `"+1"` | | The level the spell is cast at |
| `activation` | an activation type (`action`, `bonus`, `reaction`, `minute`…) | | Its casting time |
| `range` | number, a formula of `@value` (the current range), or `{ value, units }` | | Its range |
| `duration` | number, a formula of `@value`, or `{ value, units }` | | Its duration (concentration kept) |
| `components` | list of `vocal`, `somatic`, `material`, `none` | | Components removed; `none`: all of them |
| `school` | a spell school | | Its school |
| `damageDie` | number | | Every damage die becomes this size (counts and scaling kept) |
| `saveDC` | number, or `"+2"` | | Its save DC |
| `retype` | `{ from, to }` | | Damage of the `from` types (all when left out) becomes `to` (a type, or `"@choices.<id>"`) |


**Where:** only inside a use, and each part only at some events:
- `activation`, `range`, `duration`, `components`, `school`, `spellLevel`, `saveDC`: `use.configure`.
- `damageDie`: `use.configure` and `use.targeted`.
- `retype`: at `use.configure` and `use.targeted` the parts are rolled as the new type; at `use.damageRoll` and
  `use.damageRolled` the rolled damage is relabelled (at `use.damageRolled` the damage to apply is worked out again).

At any other event it changes nothing and warns in the console.

```js
{ id: "quickened", on: "use.configure", offer: "casting", do: [{ type: "change", activation: "bonus" }] }
```

### `check`

**Check.** An ability or skill check against a DC. An activity's own check is the [`use`](#use) action.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ability` | an ability, or a list | editor: `"str"` | The ability checked (the first) |
| `skill` | a skill, or a list | | A skill check: the creature's best of those listed |
| `dc` | number or formula | editor: 10 | The DC (`"@origin.dc"`) |
| `to` | whom ([section 3](#3-words-used-on-this-page)) | | Who rolls, at a use event |
| `by` | `source`, `self`, or another creature word | | Someone else rolls, through its owner: Sanctuary's attacker |
| `label` | text | the document's name | Its name on the roll's note |
| `flavor`, `rollMode`, `killAnim`, `macro`, `magic`, `damageFirst`, `incapacitated`, `perStack` | | | As [`save`](#save)'s over-time fields |

**Where:** the same paths as [`save`](#save), tried in the same order.

**Branches:** `ifPassed` on a success, `ifFailed` on a failure (any creature's, with `to`).

```js
{ id: "free", on: "action", label: "Break free", do: [{ type: "check", skill: ["ath", "acr"], dc: "@origin.dc", ifPassed: [{ type: "end" }] }] }
```

### `count`

**Count saves.** OverTime's save and fail counts, as midi converts them: counts down on the effect and, when it
reaches the count, applies `replacement` and then ends the effect or makes it permanent (its turn saves stop).

| Key | Type | Default | Meaning |
|---|---|---|---|
| `counts` | `saves`, `fails` | `saves` | What is counted |
| `max` | number | | How many. Left out: the effect ends now, unless it is already permanent |
| `mode` | `remove`, `permanent` | `permanent` | When reached: end the effect, or make it permanent |
| `replacement` | text | | Applied when reached: a status, an effect uuid or a macro |
| `reset` | number | | The other count starts again at this |
| `only` | `reset` | | Only reset (set this count to `reset`), counting nothing |

**Where:** only on an effect; elsewhere nothing. Usually in a save's `ifSaved` / `ifFailed`.

```js
{ id: "petrify", on: "turnEnd", do: [{ type: "save", applying: true,
  ifSaved: [{ type: "count", counts: "saves", max: 3, mode: "remove" }], ifFailed: [{ type: "count", counts: "fails", max: 3, mode: "permanent", replacement: "petrified" }] }] }
```

### `counter`

**Count (add to or set a count).** A count kept by name, read as `counts.<name>` in conditions and `@counts.<name>` in
formulas.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | *needed* (editor: `"total"`) | The count's name |
| `add` | number or formula | 1 (editor: `"1"`) | Added to the count; a negative amount takes away |
| `set` | number or formula | | The count becomes this. When given, `add` isn't read |
| `where` | `effect`, `area`, `creature` | `effect` on an effect's rule, else `creature` | Where the count is kept |
| `per` | `turn`, `round` | `turn` | With `where: "creature"`: the count lasts for the turn, or the round, it was changed in |

**Where:**
- `effect`: on the effect holding the rule, for this rule (also read as `entry.counts.<name>`). On an item or
  activity, nothing.
- `area`: on the event's area at an area event, else on the areas the effect's applying activity placed (a charging
  spell's bead). The area's rules also read it as `event.area.counts.<name>`, and a use the area makes with `to: "area"`
  as `@trigger.area.counts.<name>`.
- `creature`: on the rule's creature, for this turn (or with `per: "round"` this round); it reads 0 once that turn or
  round has passed.

`counts` holds the creature's counts, the event's area's and the rule's effect's together; a name kept in more than
one reads the effect's, then the area's. The rule's later actions and conditions see the new value.

**Branches:** `then` when the count was added to or set, `else` when nothing was counted (no name, adding 0, or nowhere
to keep it).

```js
{ id: "destroyed", on: "hit", do: [{ type: "counter", name: "destroyed" }, { type: "end", if: "counts.destroyed >= 3" }] }
```

```js
{ id: "taken", on: "damaged", do: [{ type: "counter", name: "taken", add: "@taken.total", where: "creature",
  then: [{ type: "tell", text: "{{counts.taken}} this turn" }] }] }
```

### `cover`

**Cover.** Answers midi's cover question for a use: a target's cover from it, or the cover the use ignores.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `level` | `none`, `half`, `threeQuarters`, `total` | editor: `half` | The target's cover from this use is at least this |
| `ignore` | list of `half`, `threeQuarters`, `total` | | Cover levels the use ignores (status cover included) |

**Where:** at `cover` and `area.cover`, inside the use. `level` needs a target: a rule on the target (its effect) at
its `cover` event, or an area's `area.cover` (Wind Wall); without one it warns and does nothing. `ignore` belongs on the
use's own activity or item.

```js
{ id: "sacred-flame", on: "cover", do: [{ type: "cover", ignore: ["half", "threeQuarters"] }] }
```

### `damage`

**Damage.** Rolls damage and adds it to the use, or deals it at once.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `formula` | formula, or `"activity"` | *needed* (editor: `"1d6"`) | What is rolled. `"activity"`: the damage parts of the rule's `activity` (in a use only) |
| `damageType` | damage type, or `"@choices.<id>"` | the use's | Its type |
| `to` | whom | in a use, the event's target, else the use's targets; else `self` | Who takes it |
| `critical` | true / false | as the use | `false`: never doubled on a critical |
| `as` | text | | Its total is kept as `rolls.<as>` for later rules of the use |
| `label` | text | the document's name | Its name on the card |
| `onSave`, `flavor`, `rollMode`, `killAnim`, `macro`, `magic`, `damageFirst`, `incapacitated`, `perStack` | | | An effect's over-time damage: see below and [`save`](#save) |

**Where:**
- **At a use event:** added to the use's damage for the creatures `to` names: `target` (the event's one target),
  `targets` (the use's damage targets), or one of the use's named sets (`hitTargets`, `missedTargets`, `failedSaves`,
  `saveTargets`). Left out, it is the event's target, else the use's targets. It is rolled at once if the use's damage
  is already rolled. `to: "self"` deals it to the holder at once. `to: "source"` deals it to the user at once when the
  holder isn't the user (a fire shield). Any other creature word (`origin`, `choices.<id>`) deals it at
  once to those creatures. At `use.target.each`, `use.end` and `use.completed` it is dealt at once to the creatures
  `to` names, else to the event's target, else to the hit targets (an attack) or the targets. `to: "target"` at an
  event about no one target deals nothing (a console warning).
- **On an effect, at any other event, with no `to` (or `to: "self"`):** the effect's over-time damage: a use made on
  the bearer with a card (the over-time fields apply). At a turn event this is the usual over-time damage. With a
  `to` naming someone else (`origin`, `source`, `target`) it is dealt to them at once.
- **Anywhere else** (an item's or actor's rule at a turn, an area event, a point, an object's event): dealt at once to
  `to`, default the holder (at an area event, the area's caster).
- Damage applied outside a use raises `damaged` (and `damaging`, `healing`) with no use: there it is dealt at once to
  `to`, default the holder. Damage a `damaged` rule deals to its own holder doesn't raise `damaged` again.

```js
{ id: "vines", on: "turnStart", do: [{ type: "damage", formula: "(@origin.spellLevel)d6", damageType: "piercing" }] }
```

### `damageChange`

**Change damage taken.** Changes the damage a creature is about to take, at one stage of working it out.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `stage` | `bonus` (extra damage), `flatReduction`, `percentReduction`, `complete` (once worked out) | `complete` (the editor starts with `flatReduction`) | Where in the working out |
| `amount` | number or formula | | The amount added or taken off |
| `multiplier` | number or formula | | A multiplier (0: none taken) |
| `damageTypes` | list of damage types | any | Only damage of these types |
| `keepAt` | number or formula | | The creature is left at least this many hit points |
| `to` | `target`, `targets`, or `choices.<id>` | the event's target, else every target | Whose damage |
| `label` | text | the document's name | Its name on the card |

**Where:** at a use event (for the event's target; else for the creatures of `choices.<id>`; else every target, worked
out per target when `amount` or `multiplier` has an `@`). At `damaging` and `healing` raised for damage dealt outside a
use (`applyTokenDamage`, a rule's damage dealt at once), with that damage. Elsewhere nothing.

```js
{ id: "cannot-heal", on: "healing", do: [{ type: "damageChange", stage: "complete", multiplier: 0, damageTypes: ["healing"] }] }
```

### `designate`

**Set the use's chosen creatures.** A choice's creatures become the use's chosen ones (what its target condition and
its area's rules read), in place of those targeted.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `to` | `choices.<id>` | | The choice (of creatures) whose answer is used |
| `label` | text | | Its name |

**Where:** meant for `use.configure`. It needs a use and an answered choice that is a list; the event isn't checked.

```js
{ id: "spare", on: "use.configure", choose: { kind: "targets", label: "Spare whom?" }, do: [{ type: "designate", to: "choices.spare" }] }
```

### `drop`

**Drop items.** The creatures drop items, through the item drop service: midi unequips them; Midi QOL World puts them
on the ground. They are out of the creature's hands either way.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `to` | whom | `target` | Who drops them |
| `what` | `"@choices.<id>"`, or item uuids | *needed* (editor: `"@choices."`, to complete) | The items: a choice's answer, or uuids. Only items the creature has are dropped |

**Where:** anywhere the creatures can be found.

**Branches:** `then` when something was dropped, `else` when nothing was.

```js
{ id: "drop", on: "use.target.saveFailed", choose: { kind: "items", ask: "subject" }, do: [{ type: "drop", what: "@choices.drop" }] }
```

### `effect`

**Effect.** Applies or removes a status or an effect.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | `apply`, `remove` | *needed* (editor: `apply`) | Anything else: nothing |
| `what` | see below | *needed* (editor: `"prone"`) | What is applied or removed |
| `to` | whom, or `anyone` (every creature on the holder's scene) | `self` | On whom |
| `whole` | true / false | false | Removing a condition: an effect that carries other things too ends whole, instead of losing only the status |
| `expiry` | `sourceStart`, `sourceEnd`, `targetStart`, `targetEnd`, `turnStart`, `turnEnd`, `useEnd` | | When the applied copy ends (dnd5e's expiry). `source…`: the next turn of the creature whose item applied it; `target…`: the next turn of the creature given it; `turn…`: the turn of whoever was acting when it was applied; `useEnd`: when the use that applied it ends, finished or aborted |
| `dependsOn` | `concentration`, or one of the item's effects (id or name) | | The copy ends with the user's concentration on the item, or with the user's copy of that effect. Not applied when it is missing |
| `dependsOnItem` | an item identifier | | The copy ends with the effect the creature has from that item of the user's. Not applied when it is missing |
| `label` | text | the document's name | Its name when the GM is asked about a spell's level (removal by filter) |

`what` can be:
- a status id (`prone`): applying adds it if missing; removing ends the condition wherever it comes from;
- one of the item's effects, by id, else by name (the rule's item, else an item that enchanted it): applying makes a
  copy; removing removes the copies made from it;
- a list, `"@choices.<id>"` or `"@config.<key>"`: each in turn;
- `{ origin: "this item" }` (removing): every effect the item or its activities applied;
- `"event.effect"` (removing): only the effect the event is about (`gainsCondition`'s), if it is on the creature;
- a filter (removing): `{ spell, maxLevel, check, statuses, fromTypes, changes }`. `statuses`: it carries one of them;
  `fromTypes`: its maker is one of these creature types; `changes`: a change key starts with one of these; `spell`:
  only spells' effects, at or below `maxLevel` (default 9), above it only on the user's spellcasting check (DC 10 + the
  level) with `check`; a spell of unknown level is the GM's call. Every part given must hold. Never the creature's own
  concentration or its items' own effects.

**Where:** anywhere. At an area event, applying or removing one of the item's effects to `target` (the creature in the area) is
the area's to give and take (removed as the creature leaves, when it came with entering).

`expiry` sets only the copy's expiry event; the copy keeps its source effect's round count, and a count delays a
`source…` / `target…` expiry by a round when the effect is applied before that creature's turn in the round. Give
"until its next turn" effects no count ([Rule Techniques](midi-next-Rule-Techniques#an-effect-until-a-creatures-next-turn)).

```js
{ id: "halt", on: "use.target.hit", do: [{ type: "effect", mode: "apply", what: "Halted", to: "target", expiry: "sourceStart" }] }
```

### `enchant`

**Enchant one of your items.** Puts an enchant activity's enchantment on one of the holder's items (one item at a
time: it comes off any other first), or takes it off.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `item` | identifier, base item or name; a list with commas; `*` | *needed* | The item(s) it may go on; `*`: any item the activity can enchant. Several fit: the user picks |
| `profile` | text | the first | Which enchantment, by name (or a setting) |
| `remove` | true / false | false | Take the activity's enchantment off those items instead |

The enchant activity is the use's when it is one, else the rule's item's first enchant activity. The enchantment ends
with the effect that activity's item put on the holder.

**Where:** anywhere the rule has a creature. Nothing fits: a warning.

```js
{ id: "enchant-club", on: "use.effects", do: [{ type: "enchant", item: "club, quarterstaff" }] }
```

### `end`

**End this effect.** Ends the effect holding the rule, as an expiry (DAE's Expiry Mode applies).

No parameters.

**Where:** on an effect, at any event. On an activity or item, at an area event (`area.entered`, `area.left`,
`area.turnStart`, `area.turnEnd`, `area.moved`), it deletes the area. Anywhere else (an item's rule at another event,
`area.ended`, `area.cover`) it does nothing.

```js
{ id: "hex-drop", on: "droppedToZero", do: [{ type: "end" }] }
```

### `fails`

**Make a use fail.** The use fails: no attack, save, damage or effects; its card is kept and says why, and what dnd5e
consumed (a spell slot) is handed back. With `to`, the use only has no effect on those creatures.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `which` | `triggering`, `use` | `use` (the editor starts with `triggering`) | The use this reaction answers (Counterspell), or the rule's own use |
| `to` | a creature word, or a list of them: `targets` (the rule's own use's targets), `self` (the holder), or another word (those of the use's targets it names) | | Only those creatures are dropped from that use's targets |
| `label` | text | the document's name | Why, on the card |

**Where:** `triggering` inside a reaction's use (a cast reaction, an attack reaction); the use it answers fails on
whichever client runs it. `use` inside a use. Otherwise nothing.

```js
{ id: "counter", on: "use.end", do: [{ type: "fails", which: "triggering", label: "Countered" }] }
```

### `grantAttacks`

**Grant attacks.** The holder may make more attacks this turn.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `count` | number or formula | 1 (the editor starts with 2) | How many |
| `filter` | `weapon`, `unarmed`, `light`, or an item identifier | `weapon` (the editor starts with `unarmed`) | What the attacks may be made with |
| `kind` | `action`, `bonus`, `reaction` | the use's activation, else `action` | Which part of the turn they belong to |
| `spends` | `action`, `bonus`, `reaction` | nothing | What each one spends (Two-Weapon Fighting's bonus action) |

**Where:** anywhere the rule has a creature.

**Branches:** `then` when granted, `else` when the count is 0.

```js
{ id: "flurry", on: "use.end", do: [{ type: "grantAttacks", count: "@self.scale.monk.flurry-of-blows", filter: "unarmed", kind: "bonus" }] }
```

### `heal`

**Heal.** Rolls healing and adds it to the use, or heals at once.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `formula` | formula | *needed* (editor: `"1d6"`) | What is rolled |
| `healingType` | `healing`, `temphp`, `maximum`, `vitality`, or `"@choices.<id>"` | `healing` | Its type. Healed at once, only `temphp` differs: everything else is hit points |
| `to` | whom | in a use, the event's target, else the use's targets; else `self` | Who is healed |
| `label` | text | the document's name | Its name on the card |

**Where:**
- **In a use** (any event with a use): added to the use's healing for the creatures `to` names: `target` (the event's
  one target), `targets`, or one of the use's named sets (`hitTargets`...). Left out, it is the event's target, else
  every target. `to: "self"` heals the holder at once, and any other creature word (`source`, `origin`,
  `choices.<id>`) heals those creatures at once. At an event about one target among `damaging`, `damaged`,
  `healing`, `use.target.each`, `use.end` and `use.completed`, that target is healed at once.
- **Anywhere else** (a turn start, a death, an area event): at once to `to`, default the holder. Unlike `damage`, an
  effect's rule heals at once too.

```js
{ id: "blessed-healer", on: "use.end", who: { is: "self" }, if: "tags.use.healedOthers > 0", do: [{ type: "heal", formula: "2 + @tags.use.spellSlot", to: "self" }] }
```

### `macro`

**Run a macro.**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | `ItemMacro`, `ActivityMacro`, a world macro's name or uuid, `function.<path>` | `ItemMacro` (editor: `ItemMacro`) | The macro. On an effect's rule, `ItemMacro` / `ActivityMacro` are the effect's item's and applying activity's |
| `pass` | text | `entry.<event>` | The pass the macro is told (`macroPass`) |
| `tag` | text | `Entry` | The tag the macro is told |
| `ownMacro` | true / false | false | The used activity's macro if it has one, else the item's |

**Where:** anywhere. In a use it is called as on-use macros are (the workflow's arguments). Outside a use it runs with
the event's data (`entryId`, `entryEvent`, `target`, `event`), and `actor`, `token`, `item`, `activity`, `entry`.
Returning `false` at a point that can be cancelled cancels the point. A macro that may not run (midi's macro
permissions) doesn't.

**Branches:** `then` when it ran, `else` when it returned `false` or `{ haltEffectsApplication: true }`, wasn't found
or may not run.

```js
{ id: "old-macro", on: "use.damageRolled", do: [{ type: "macro", name: "ItemMacro" }] }
```

### `modifier`

**Roll modifier.** Advantage, disadvantage and the like on rolls, before they are made.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | `advantage`, `disadvantage`, `noAdvantage`, `noDisadvantage`, `critical`, `noCritical`, `criticalThreshold`, `fumble`, `noFumble`, `success`, `fail`, `min`, `max` | *needed* (editor: `advantage`) | The modifier |
| `value` | number | | `criticalThreshold`, `min`, `max`: the number |
| `rolls` | roll kinds | all | The rolls it is for |
| `to` | whom: `self`, `target`, `targets`, `source`, `choices.<id>`... | `self` | Whose rolls (at a use event) |
| `label` | text | the document's name | Its name on the roll |

**Where:**
- At a use event: on the rolls the named creatures make in this use. `criticalThreshold`: the attack scores a critical
  at `value` or higher, against the event's target, else every target.
- At `roll.preRoll`: on the rolls of the creature rolling (`to` isn't read). `offer: "ask"` asks before the d20 is
  rolled; `toggle` while on.
- Not at points, and nowhere else.

```js
{ id: "adaptation", on: "roll.preRoll", who: { is: "self" }, if: "event.kind === 'save'", do: [{ type: "modifier", mode: "advantage", rolls: ["save"] }] }
```

### `move`

**Push, pull or slide.** Forced movement, or placing a creature inside, beside or outside something.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `push`, `pull` | feet (number or formula) | 0 (editor: `push: 10`) | Away from, or towards, `from`; `pull` when given, else `push` |
| `slide` | feet | | In the direction `angle`; when given, push and pull aren't read |
| `angle` | degrees, 0 = east | 0 | The slide's direction |
| `from` | `source` (the use's user), `self` (the holder), `area` (the use's area's centre) | `source`: the use's token, else the holder | What they move from or towards |
| `to` | whom: `target`, `targets`, `self`, `source`... | the subjects | Who moves. Left out: the event's target; else in a use, the hit targets (an attack), those who failed the save (a save), or the targets |
| `place` | `inside`, `beside`, `outside` | | Put the creature inside or beside `from`'s creature, or outside the use's area (without `to`: every creature partly in it) |

**Where:** anywhere it finds creatures to move; `place: "outside"` needs a use that placed an area.

**Branches:** `then` when someone moved, `else` when nobody did.

```js
{ id: "thunderwave", on: "use.target.saveFailed", do: [{ type: "move", push: 10, from: "source" }] }
```

### `moveArea`

**Move its area.** The user moves the area the rule's item placed (the most recent, not one attached to a token) to a
point picked within the distance.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `within` | number or formula | 30 | How far it may move |
| `teleport` | true / false | false | Moved at once: creatures it passes over don't enter it. Otherwise it moves a grid step at a time |

**Where:** anywhere the rule's item has a placed area on the scene; none: a warning.

```js
{ id: "move-beam", on: "use.end", do: [{ type: "moveArea", within: 60 }] }
```

### `opportunityAttack`

**Opportunity attack.** Offers the holder's melee attacks (and its other opportunity reactions) against a creature, as
its reaction, with the usual checks (incapacitated, reaction used, the owner's reaction setting).

No parameters.

**Where:** an event with a creature to strike: the event's source (the mover at `reachEntered`, `reachLeft`, a
move; the attacker in a use), else a `near` rule's creature, else the target.

**Branches:** `then` when taken, `else` when not.

```js
{ id: "polearm", on: "reachEntered", do: [{ type: "opportunityAttack" }] }
```

### `perception`

**Perception.** Answers midi's perception question for a use: whether a creature gains from being Invisible.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `invisible` | true / false | | `false`: no advantage attacking, no disadvantage for its attackers |

**Where:** at `perception`, inside the use. It is about the target at a target's event, else the user.

```js
{ id: "shining", on: "perception", do: [{ type: "perception", invisible: false }] }
```

### `reactionOffers`

**Change what the reaction prompt offers.** Changes the activities offered in the holder's reaction prompt.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `replace` | true / false | false | Drop every activity offered (other offers stay) |
| `keep` | condition | | Keep only the activities it holds for |
| `remove` | condition | | Remove those it holds for |
| `add` | condition | | Add the holder's own activities it holds for that it can use now (a spell prepared, with a slot) |

Each condition reads `offered`: `activity`, `item`, `castingTime` (its activation type) and `singleTarget` (one
creature, no area). They run in the order above. An empty condition is as one not given.

**Where:** only at `reactionOffers`.

**Branches:** `then` when the offers changed, `else` when not.

```js
{ id: "war-caster", on: "reactionOffers", if: "event.reaction === 'isOpportunity'", do: [{ type: "reactionOffers", add: "offered.castingTime === 'action' && offered.singleTarget" }] }
```

### `restore`

**Regain spell slots or uses.** Spent spell slots (never pact slots), or the uses of an item or of one of its
activities, come back to the holder or the creatures `to` names.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `what` | `slots`, `uses` | `slots` | What is regained |
| `to` | whom | `self` | Who regains them: each in turn |
| `level` | formula, or `"lowest"` | | `slots`: one slot of this level; `lowest`: of the lowest level with one spent. When given, `total` isn't read |
| `total` | formula | editor: `"1"` | `slots`: slots whose levels add up to at most this; that creature's user picks (the highest suggested) |
| `maxLevel` | number | 9 | `slots`: no slot above this level |
| `item` | an item identifier, else its name | | `uses`: the creature's item (Font of Magic: `font-of-magic`) |
| `activity` | an activity's id, identifier or name | | `uses`: that activity of the item, not the item's own uses |
| `amount` | formula | all | `uses`: how many come back |
| `label` | text | the document's name | The slots prompt's title |

**Where:** anywhere the rule has a creature.

**Branches:** `then` when something was regained, `else` when nothing was spent.

```js
{ id: "arcane-recovery", on: "use.end", do: [{ type: "restore", what: "slots", total: "ceil(@self.classes.wizard.levels / 2)", maxLevel: 5 }] }
{ id: "font", on: "use.end", do: [{ type: "restore", what: "uses", item: "font-of-magic" }] }
{ id: "ally", on: "use.end", choose: { kind: "allies", max: 1 }, do: [{ type: "restore", what: "slots", level: "lowest", to: "choices.ally" }] }
```

### `retarget`

**Retarget.** The attack goes to another creature, or to nobody.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `to` | `self` (the holder), `choose`, `none`, a token uuid | *needed* (editor: `choose`) | Where it goes. `choose`: the attacker's user picks among the creatures in range |
| `orLose` | true / false | false | With `choose`: no pick loses the attack |
| `label` | text | the document's name | Its name on the card |

**Where:** at `targeted` (the target is replaced at once and the new one has its own `targeted`), `attacked` and `hit`
(replaced at the hit check; `to: "none"` at `hit` is a miss). Each target is redirected once per use. Not for a use
with an area. Elsewhere it warns and does nothing.

**Branches:** `then` when redirected; never `else`.

```js
{ id: "ward", on: "targeted", do: [{ type: "save", ability: "wis", dc: "@origin.dc", by: "source",
  ifFailed: [{ type: "retarget", to: "choose", orLose: true }] }] }
```

### `roll`

**Roll dice.** Rolls a formula, shows it in chat and keeps the total for the rule's later actions.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `formula` | formula | *needed* (editor: `"1d4"`) | What is rolled |
| `as` | text | `"roll"` | The total is `rolls.<as>` in the later actions' conditions and `@rolls.<as>` in their formulas |
| `label` | text | the document's name | The chat flavour |

**Where:** anywhere.

```js
{ id: "recall", on: "use.end", do: [{ type: "roll", formula: "1d4", as: "d4" }, { type: "restore", what: "slots", level: "@rolls.d4", if: "rolls.d4 <= 3" }] }
```

### `save`

**Save.** A saving throw against a DC, or the save that applied the rule's effect. An activity's own save is the
[`use`](#use) action.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ability` | an ability, or a list | editor: `"dex"` | The ability saved with (the first) |
| `dc` | number or formula | editor: 10 | The DC (`"@origin.dc"`) |
| `applying` | true / false | | On an effect's rule: the ability and DC of the save that applied the effect, in place of `ability` and `dc` (the over-time path, and the `action` event) |
| `to` | whom | | Who rolls, at a use event |
| `by` | `source`, `self`, or another creature word | | Someone else rolls, through its owner |
| `damage`, `damageType`, `onSave` | formula; damage type; `half`, `none`, `full` | `onSave: none` | Over-time path: damage taken on a failure, and on a success |
| `label` | text | the document's name | Its name on the roll's note or card |
| `flavor`, `rollMode`, `killAnim`, `macro`, `magic`, `damageFirst`, `incapacitated`, `perStack` | | | Over-time path: the card's text and roll mode, a kill animation, a macro run each time, a magical effect's save (default: when the applying item is a spell), damage before the save, rolled though incapacitated, damage once per stack |

**Where:** the first path that fits is taken:
1. `by` given (with `ability` / `skill` and `dc`): that creature rolls.
2. At a use event, with `to` and without `applying`: those creatures roll.
3. At the `action` event, or on a scene object: the creature taking the action (the event's `source`) or using the object rolls; it needs
   `ability` and `dc`, or on an effect `applying`.
4. Otherwise, on an effect: the over-time path, a use made on the bearer with its card (at a turn event, the usual
   save each turn). On an item or activity this does nothing.

An activity's own save (its DC, damage and effects) is rolled with [`use`](#use): at a use event `{ type: "use",
activity: "<id>", to: "hitTargets", consume: false, configure: false }`, a triggered use run when the use completes
(`to: "target"` only at an event about one target, such as `use.target.each`);
elsewhere `{ type: "use", activity: "<id>" }`, used at once with nothing consumed. Its `ifSaved` / `ifFailed` follow the
subjects' saves.

**Branches:** `ifSaved` on a success, `ifFailed` on a failure (any creature's, with `to`).

```js
{ id: "close-wound", on: "turnEnd", do: [{ type: "save", ability: ["con"], dc: "15", ifSaved: [{ type: "end" }] }] }
```

### `search`

**Search with no check of a use's.** The creature searches where it stands: what its scores find within Search's reach
is revealed. For a search that takes time (an effect's rule). The Search action itself is `act`.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `take` | number or formula | | That number on the die with each skill searching allows (20 is take 20): no check is made |
| `rolls` | number or formula | | The best of that many checks made unseen with each skill; only a find is said |

One of the two is needed.

**Branches:** `then` when something was found, `else` when nothing was.

```js
{ id: "searched", on: "ended", if: "event.expired", do: [{ type: "search", take: "20" }] }
```

### `show`

**Hide or show a token (from players).** Sets the tokens' GM-hidden state.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `to` | whom | the subjects | Whose tokens |
| `hidden` | true / false / `toggle` | true | `false` shows them; `toggle`: each token the other of the two |

**Where:** anywhere. The editor offers `toggle` only with Midi QOL World; without it, `toggle` is typed in the rule's
JSON. With Midi QOL World, an object's rule can also hide or show the scene's documents:
[`show` (scene documents)](#show-scene-documents).

```js
{ id: "rise", on: "originTurnStart", do: [{ type: "use", activity: "<zombie summon id>", place: "target" }, { type: "show" }, { type: "end" }] }
```

### `table`

**Roll table.** Draws from a table; the drawn row's actions run as the rule's.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `uuid` | a roll table's uuid | | A core table, drawn as core draws it (its chat card); a result's `flags.midi-qol.do` actions run |
| `find` | `{ name, uuids }` | | A world table by name, else the first of the uuids that is a table, else the `rows` |
| `formula` | formula | `"1d20"` | The roll for `rows` |
| `rows` | list of `{ range: [low, high], label, do }` | | Rows kept on the rule: the row whose range holds the total runs its `do` |
| `id` | text | the rule's id (editor: `"table"`) | The key of its note on the use's card |
| `as` | text | | Its total is kept as `rolls.<as>` for the rule's later actions (`@rolls.<as>` in their formulas) |
| `speaker` | whom (`self`, `target`, `source`, `origin`) | the rule's creature | Whom its chat card speaks as (a core table's card, and inline rows' note outside a use) |

The result of inline rows is a note on the use's card (whispered as the reveal setting says), else a chat message.

A book's table can be drawn for its text while rows of the rule's own act on the same roll: draw it with `as`, then a
second `table` whose `formula` is `@rolls.<as>` holds the rows with their actions.

**Where:** anywhere.

```js
{ id: "wild", on: "use.end", do: [{ type: "table", formula: "1d4", rows: [
  { range: [1, 2], label: "Nothing happens" },
  { range: [3, 4], label: "A burst of fire", do: [{ type: "damage", formula: "2d6", damageType: "fire", to: "self" }] }] }] }
```

### `tell`

**Tell (a chat message).** A chat message to the GMs and the owners of `to`'s creatures, to the GMs only, or to
everyone.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `text` | text | (editor: `""`) | The message. `{{value}}` is where `value` goes (else after the text); any other `{{ expression }}` is worked out in place. A list gives one item per line |
| `value` | condition (an expression) | | A value to show |
| `page` | a journal page's uuid | | A page shown after the text (its name as a heading, then its content) |
| `to` | whom, `gm`, `all` | `self` (on an object: the creature using it) | Whose owners see it, with the GMs. `gm`: only the GMs; `all`: everyone |
| `label` | text | the rule's label | A heading |

**Where:** anywhere. An object's rule (Midi QOL World) speaks as the object; any other speaks as the first of `to`'s
creatures, else the rule's creature.

**Branches:** `then` when sent, `else` when there is nothing to say (the text came out blank and there is no page).

```js
{ id: "sense", on: "use.end", do: [{ type: "tell", text: "You sense: {{value}}", value: "nearby({ within: 30 }).length" }] }
```

```js
{ id: "read", on: "object.used", label: "Read", do: [{ type: "tell", text: "Turn back.", page: "<journal page uuid>", to: "self" }] }
```

### `transfer`

**Transfer damage.** Part of the damage a creature is about to take goes to someone else, or to a pool.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `amount` | `all`, `half`, or a formula | `all` | How much (at most the damage; `half` rounded down) |
| `to` | `origin`, `self` (the holder), `pool`, or a token uuid | `origin` | Who takes it. `pool`: the uses of the rule's activity, else its item (Arcane Ward) |
| `damageType` | a damage type, `none` | the target's types in proportion | The type the other creature takes it as; `none`: in full, no resistance |
| `keep` | true / false | false | The creature still takes all of it (Warding Bond's "you take the same amount") |
| `label` | text | the document's name | Its name on the card |

**Where:** only at `damaging`, in a use or for damage dealt outside one. Elsewhere it warns and does nothing.

```js
{ id: "bond", on: "damaging", do: [{ type: "transfer", to: "origin", keep: true }] }
```

### `update`

**Set a stored field of an actor or token.** Sets one stored field once.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `to` | whom | the subjects | Whose |
| `document` | `actor`, `token` | `actor` | The actor or its token |
| `field` | text | *needed* | The field's path (`system.attributes.death.success`) |
| `value` | formula | editor: `"0"` | The value: a formula on the rule's data (`@self.…`, `@target.…`, `@rolls.<as>`; with `to: "targets"` each target is `target` for its own value); a true/false or text field takes it as written |

**Where:** anywhere. Refused (with a console warning) for a field that isn't stored, one calculated when unset, and a
token's `x`, `y` and `rotation` (use `move`).

```js
{ id: "spare", on: "use.target.each", do: [{ type: "update", to: "target", field: "system.attributes.death.success", value: "3" }] }
```

### `use`

**Use an activity.** Uses an activity, with its own card, rolls and effects. This is also how a rule rolls an
activity's own save or check.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `activity` | `this`, an activity's id or identifier, or `"@config.<key>"` | *needed* (editor: `this`) | The activity |
| `item` | an item identifier, or an item's uuid (`"@choices.<id>"`) | | Another item: the holder's by identifier, or the one given by uuid. Its activity named, else its first of the type named, else its first |
| `to` | see below | | On whom |
| `place` | `target`, `area`, `random` | | `target`: a summon's creatures placed where the (first) subject is (at an area event: an activity with an area of its own centred on the creature). `area`: the activity's own template placed at the event's area's centre (at a use event: the area that use placed); its targets are those inside. `random`: a summon's creatures placed on a random unoccupied space within `within` feet of the holder (one a creature could reach from it without crossing a wall), not placed by the user |
| `within` | number (feet) | 30 | `place: "random"`: how far |
| `near` | `{ within, max, of, withTarget, disposition, wallsBlock }` | `within: 30` | With `to: "near"`: the creatures within `within` feet of the holder (`of: "target"`: of the target; `withTarget`: the target too), `disposition` `any` / `enemy` / `ally` (the holder's); `wallsBlock: false`: those behind a wall too; `max` that many, picked by the holder's player or the nearest, default all where it runs at once and 1 at a use event |
| `condition` | a condition | | It is used only if this holds (the first creature it goes to as `target`) |
| `ability` | an ability, or `spellcasting` | | The ability of its attack and damage rolls (`spellcasting`: the triggering spell's at a use event, the rule's item's elsewhere). Not at an area event |
| `consume`, `configure` | true / false | true at a use event, false elsewhere | Whether it spends its resources and shows its dialog. Not at an area event (the area's use never does) |
| `rollAs`, `chain` | | `rollAs: "self"` | At a use event only, as Trigger Activity's settings: who it is rolled as, the chain limit |
| `rollModifier`, `rolls` | `advantage` / `disadvantage`; roll kinds | | The rolls of those it goes to get it, in that use. Not at an area event |
| `label` | text | | Its name |
| `overtime` | text | | Instead of an activity: an ActivityOverTime change, by name |

**Where:** it depends on the event:
- **At a use event** (and `use.completed`): a trigger, run when the use's card is complete (at `use.completed`, at
  once). `to`: the use's own words `targets` (default), `hitTargets`, `missedTargets`, `failedSaves`, `saveTargets`,
  `near`, `retarget` and `area` (the creatures in the area the use placed), or `target` (the event's one target), or any other creature word: `self` (the holder,
  which is not the use's user when another creature's rule triggers it), `source`, `origin`, `choices.<id>`.
  `this` is the use's own activity.
- **At an area event:** the area uses it on the creature in the area (`to` and `near` are not read); `place: "area"`
  puts its template at the area's centre. `this` is the rule's own activity, else the activity that placed the area.
- **Elsewhere** (a turn, `area.ended`, a death, an object's event): used at once, nothing consumed, on `to` (whom, plus
  `near` and `area`: the creatures in the event's area), else the subjects. `place: "area"` uses it at the event's
  area's centre. Here `this` is the rule's own activity (an activity's rule) or the activity whose use applied the effect (an effect's rule); an item's rule names the activity.
- **`overtime`** (no `activity`): on an effect at `turnStart` / `turnEnd`, that ActivityOverTime change.

**What the used activity knows of the use that started it (`@trigger`):** at a use event, and for an activity's
Trigger Activity setting, the used activity is prepared with the triggering use's facts. Its formulas (damage, save
DC, scaling) read them as `@trigger.<name>`:

| `@trigger.` | What |
|---|---|
| `mod` | The modifier of the ability the triggering use attacked (or saved) with; 0 when it has none |
| `ability` | That ability (`str`, `dex`...) |
| `damageType` | The triggering activity's first damage type |
| `mastery` | The weapon mastery dnd5e chose for the attack, for a weapon its user has mastered |
| `attack.total`, `attack.critical`, `attack.fumble` | The triggering attack roll, when there was one |
| `item.name`, `item.uuid`, `item.type` | The triggering item |
| `activity.name`, `activity.uuid`, `activity.type` | The triggering activity |
| `actorUuid` | The creature whose use it was |
| `area.counts.<name>` | A use an area makes with `to: "area"`: the area's counts (and `mod` is 0; the rest are absent) |

**A damage part with no damage type** on the used activity deals `@trigger.damageType`: the type of the use that
started it. Give the part a type and it deals that one. (Weapon Mastery's Graze: an untyped part of `@trigger.mod`
is "ability modifier damage of the weapon's type".) Where `use` runs at once (a turn, a death) there is no `@trigger`.

**Branches:** by what the activity rolls: a save activity `ifSaved` when every subject saved, `ifFailed` when any
failed; a check activity `ifPassed` / `ifFailed` the same way; an attack with no save `ifHit` when it hit any subject,
`ifMissed` when it hit none. A use of an activity that rolls none of these takes no branch, and `use` takes no
`then` / `else`. At a use event the branch is taken once the triggered use has completed.

```js
{ id: "area-1", on: "area.entered", do: [{ type: "use", activity: "spirit-guardians-save" }] }
```

## 5. Midi QOL World's object actions (7)

These need **Midi QOL World**: it registers six actions for scene objects (doors, walls, tiles, regions...) and extends
midi's [`show`](#show) to the scene's documents. Apart from `sound` (and `show` of a creature's token, which is midi's),
they act only in a rule stored on an object, and the change is made by the GM, only if the action is one the object's
rules store. Their labels are in English only. None but `examine` reports a result. To say something from an object,
use midi's [`tell`](#tell): an object's rule speaks as the object.

### `door`

**Set a door.**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `door` | a wall's uuid (the object's scene) | | The door |
| `state` | `open`, `closed`, `locked`, `toggle`, `follow` | *needed* (editor: `open`) | `toggle`: open ↔ closed. `follow`: open while the object's state is on or open, locked while it is `locked`, else closed |

```js
{ id: "door", on: "object.state", do: [{ type: "door", door: "<wall uuid>", state: "follow" }] }
```

### `examine`

**Examine.** The creature rolls the best of the skills (no DC); every result whose DC the total meets is shown.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `skills` | skills | Investigation (editor: `["inv"]`) | The skills |
| `to` | `self` (the user and the GMs), `gm`, `all` | `self` | Who sees the results |
| `results` | list of `{ dc, text, page }` | | What is shown at each DC: text, a journal page (uuid), or both |

**Branches:** `then` when the total meets the lowest DC, `else` when not; neither without results.

```js
{ id: "inscription", on: "object.used", label: "Study the runes", do: [{ type: "examine", skills: ["arc", "his"], results: [{ dc: 12, text: "A warding glyph." }] }] }
```

### `objectState`

**Set the object's state.**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `set` | text | | The state (ignored if the object lists states and this isn't one) |
| `step` | `next`, `previous` | `next` | Without `set`: the next or previous of the object's states, round from the end |
| `object` | an object's uuid (the same scene) | this object | Whose state |

A change raises the object's `object.state` event.

```js
{ id: "toggle", on: "object.used", label: "Pull the lever", do: [{ type: "objectState", step: "next" }] }
```

### `show` (scene documents)

**Show or hide.** midi's [`show`](#show), extended: with `documents`, or with `hidden: "follow"`, it hides or shows
documents on the object's scene, through the GM; otherwise it is midi's (a creature's token).

| Key | Type | Default | Meaning |
|---|---|---|---|
| `documents` | list of uuids (the object's scene) | (editor: `[]`) | What is hidden or shown |
| `hidden` | `true`, `false`, `toggle`, `follow` | `true` (editor: `true`) | `toggle`: each the other of the two; `follow`: shown while the object's state is on or open |
| `to` | whom | the subjects | Without `documents`: whose token (midi's `show`) |

The scene's documents are hidden or shown only by a rule stored on an object.

```js
{ id: "reveal-passage", on: "object.state", do: [{ type: "show", documents: ["<tile uuid>"], hidden: "follow" }] }
```

### `sound`

**Play a sound.**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `src` | a sound file | | The sound |
| `volume` | 0 to 1 | 0.8 | Its volume |
| `everyone` | true / false | true (the editor's box starts unticked) | `false`: only on the client running the rule |

It works from any home, not only an object's. A stored `everyone: false` keeps the sound to one client; leaving the key
out plays it to everyone.

```js
{ id: "creak", on: "object.opened", do: [{ type: "sound", src: "sounds/doors/creak.ogg" }] }
```

### `texture`

**Change a tile's image.**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `src` | an image file | | The new image |
| `tile` | a tile's uuid (the same scene) | this object | Which tile |

```js
{ id: "lit", on: "object.state", do: [{ type: "texture", src: "tiles/brazier-lit.webp" }] }
```

### `trap`

**Set off a trap.** A trap item set off on the creature's token, by the GM.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `item` | a trap item's uuid | | The trap |
| `band` | `1`, `5`, `11`, `17`, or blank | blank: the creature's level | The level band its numbers are taken from |

```js
{ id: "needle", on: "object.trapTriggered", do: [{ type: "trap", item: "<trap item uuid>" }] }
```

## 6. Actions from other modules

A module registers its own actions with `MidiQOL.entries.registerAction(type, handler, { model, label, ... })`; they
appear in the editor beside midi's, with the fields their model gives. Its handler's result picks `then` or `else` as
midi's do: `{ success }`. A handler that rolls returns `{ success, rolled: "save" | "check" | "attack" }` to pick that
roll's pair instead (`ifSaved` / `ifFailed`, `ifPassed` / `ifFailed`, `ifHit` / `ifMissed`).

Registered for a type that already exists, a handler takes that action's place: it is given the previous handler as
`run.base`, to hand on what it doesn't do itself (Midi QOL World's `show` acts on the scene's documents and passes a
creature's token to midi's), and its model, label and words replace the previous ones. Without a `priority` it keeps
the previous one's. The function `registerAction` returns puts the previous handler back.

`MidiQOL.entries.actions()` lists every registered action in a running world. See [Extending midi](midi-next-Extending).
