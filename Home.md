# midi-qol

midi-qol automates attacks, damage, saving throws and effects for the D&D 5e system in Foundry VTT. The current
release is **14.7** (Foundry 14, dnd5e 6.1); its versions, documents and migration guides are
[further down](#midi-qol-14x-the-current-release). The next generation, **midi-next** (midi-qol 14.20.0, an alpha test, not a beta), changes
far more than a release usually does, and this page starts with what is new in it.

## What's new in midi-next (14.20)

midi-next keeps midi's engine (attacks, saves, damage, effects) and aims to keep 14.7's settings, macros and effect
flags working, and adds a great deal around it. An item's special behaviour can be data instead of a macro, midi follows the whole turn rather than one
use at a time, a player answers every prompt in one place, and a use usually survives a reload. Companion modules
add an editor, content, world generic actions, HUDs and recaps. It is for Foundry 14 and dnd5e 6.1. Setting it up,
requirements and every page about it: **[midi-next: start here](midi-next)**.

### At a glance

| | midi-qol 14.x | midi-next |
|---|---|---|
| A feature with special behaviour | usually a macro | often a **rule**: data on the item, read as sentences and edited key by key |
| Automating a book's item | a replacement item to swap in | an **overlay**: the book's item stays, the automation is added to it |
| Editing an item's automation | a sheet per activity and effect | one window for the whole item, read as rules text; an activity's attack, save, damage and targeting edited from its sentence (Midi QOL Editor) |
| A player's turn | midi resolves each use | midi tracks the turn: what is spent, what is left, what is legal, and why not |
| Prompts | one dialog per bonus or reaction | reactions as one prompt per player per event, bonuses as rows to tick; a countdown where there is a time-out |
| A roll's total | the dice and a number | each term named, with where advantage came from |
| Lingering areas | a template and a macro | areas with rules for entering, leaving and turns in them; barriers with real walls |
| A reload in the middle of a use | the use is lost | in most cases the use carries on from its chat card |
| Extras | separate modules on midi's hooks | companion modules on midi's services: editor, content, world objects, HUDs, statistics, recaps, readied actions |

### What a table notices first

- **Sample items you can read.** Every sample item's automation is shown in words on its sheet ("When the bearer is
  hit, if the attacker applied this, deal 1d6 necrotic damage to the target"), and much of it is rules, not code.
- **Book items automated in place.** With Midi QOL Content, overlays automate the dnd5e items already in the world
  (metamagic, Weapon Mastery, Extra Attack, Sentinel, Stunning Strike…) without swapping them out.
- **The turn is tracked.** Actions, attacks and movement are counted (bonus actions and reactions with their Enforce
  settings on); a use that isn't allowed now can say why. With the setting on, opportunity attacks are offered as a
  creature leaves reach.
- **Fewer dialogs.** Reactions (Shield) come as one prompt per player per event, and a roll's optional bonuses (a
  smite offered on a hit) as rows to tick, in place of a dialog for each.
- **Cards that explain.** Each roll's terms are named, advantage shows its sources, and a card says who it is
  waiting for.
- **Areas that act.** Spirit Guardians, Moonbeam, Wall of Fire and Wall of Force work as areas with their own rules
  and walls.
- **Optional hub and HUDs.** A per-player action bar with an inbox for prompts, or Midi QOL DAS HUD, Argon Combat HUD
  or Foundry's hotbar.

### Companion modules

midi-next is kept to the engine; what not every world needs is in separate modules, each released as 14.20.0 with
midi-next. Details: **[Companion modules](midi-next-Companion-Modules)**.

| Module | What it adds |
|---|---|
| **Midi QOL Content** | Sample items written as rules, 70+ overlays that automate the book's items in place, the SRD Items proof of concept (SRD spells to 3rd level, many automated with rules only), recipes and sample effects. Recommended for every world |
| **Midi QOL Editor** | The item view: one window that reads a whole item (activities, effects, rules) as rules text. An activity is edited from its sentence; a rule opens beside it to edit key by key. With recipes and an Automation tab. For anyone writing automation |
| **Midi QOL World** | World generic actions: looting, items dropped on the ground, containers with locks and traps, attackable doors and chests, pickpocketing, and objects with their own rules (a lever that opens a door, a trap) |
| **Midi QOL DAS HUD** | A turn HUD adapted from DAS · Combat UI: action bar, party portraits and initiative strip on midi's action economy |
| **Midi QOL Roll Statistics** | Attacks, hits, criticals, damage, kills and saves per creature and player, per session and all time |
| **Encounter Chronicle** | A battle report when a combat ends (outcome, awards, damage chart, timeline, an optional AI-written chronicle) and a history of fights |
| **Readied Actions** | The Ready action: pay now, choose a trigger, and be prompted when it happens |
| **Midi QOL Setup Wizard** | A step-by-step first setup: modules, how automated the table is, which features are on |

The rest of this section goes through each area in detail.

### 1. Items automated with less code

- **Rules in words on every sheet**: dnd5e's item, activity and effect sheets show what midi automates as sentences;
  item and container sheets have a **Midi rules** tab for it, and clicking a rule opens it for editing. The sentences
  are for reading: a rule is edited as an outline of its stored keys (each key with its own input: a list, a formula, the
  condition builder; anything no input can show as JSON), on each document (an activity's Rules tab, an item's or
  effect's Midi QOL settings).
- **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** (a companion module) changes what an author sees
  most: one window reads the whole item as rules text, the activities included. In an activity's sentence each
  changeable part (its attack, save, damage, targeting) is a chip; clicking it edits only that part. A rule selected
  opens in an inspector as the same outline of its keys the sheets use.

  > **When used** (an action), **target** ⟨one creature⟩ within ⟨60 ft⟩, who makes a ⟨Wisdom⟩ save against ⟨your spell DC⟩.
  > **If it fails:** deal ⟨1d8⟩ ⟨necrotic⟩ damage · ⟨+ effect⟩   **If it succeeds:** ⟨nothing⟩

- **No activity types to learn** (in Midi QOL Editor). The author picks what happens to the target (an attack, a save, a check, damage,
  healing, nothing rolled) and how it is targeted; midi makes the dnd5e activity underneath.
- **Some things that needed macros are now data**: metamagic, Ensnaring Strike, Spirit Guardians, Toll the Dead,
  Mirror Image, Warding Bond, Arcane Ward, Haste, Chain Lightning, Chromatic Orb's leap, Blessed Healer. Legendary
  Resistance and the Light property's extra attack need no JavaScript code. Not everything can be written as a rule:
  how much of the SRD can be has not been measured, and a rule can still run a macro for what data can't say.
  Many combinations of a rule's events, conditions and actions have been tested, but not all of them, so bugs may well
  exist in combinations not tried yet.
- **Overlays**: [Midi QOL Content](https://github.com/tposney/midi-qol-content) ships a compendium of overlay items. Each adds automation to the book's item of the same
  identifier, on every copy in the world, without replacing it. A world setting and a switch on each item turn them
  on or off.
- **SRD spells as rules, to look at**: Midi QOL Content's *MidiQOL SRD Items* compendium is a proof of concept: the SRD
  cantrips and 1st- to 3rd-level spells, many automated with rules only (no macros, some only in part), the rest as
  dnd5e ships them. Divine and Searing Smite offered on a melee hit, Command's and Fear's drop, Vampiric Touch's Touch Again,
  Slow, Hypnotic Pattern, Darkness as an area of darkness. Not a supported item set: copy what is useful.
- **Effects that last while an item is held**: the special duration **Unequipped** ends an effect when its item is
  unequipped or leaves its owner (Shillelagh's enchantment).
- **Convenient Effects** are not applied to an item that is a midi automation (its own effects would be doubled),
  unless the activity says otherwise.
- **An overlay stands down for an item that is already automated.** If the item is Cauldron of Plentiful Resources'
  or Coven's Automation Toolkit's automation, has an item macro or an onUse macro, or has entries of its own, midi
  is meant to leave it alone: nothing is added to it and the overlay's behaviour doesn't run. The TroubleShooter's Automation tab
  says which automation is in use.
- **Macros still work**, and show in the editor as phrases ("run ⟨the item's macro⟩").

- **Rules can be put on an actor, an item, an activity, an effect or a world object.** By default a rule responds to
  events about what it is on: an item's or activity's rules to its uses, an effect's to the creature that has the
  effect, an object's to what is done to it. When an effect is applied to a creature, its rules go with it.

More: [Rules](midi-next-Rules) (worked examples), [Item specification](midi-next-Item-Specification), [Authoring and overlays](midi-next-Authoring-and-Overlays).

### 2. The turn

- **Action economy.** Actions, bonus actions and reactions are spent, refunded and reset in one place. Reactions and
  bonus actions are tracked only when their Enforce settings are on (off by default). A use that isn't legal now can
  say why: the action, bonus action, reaction or one-spell-slot-a-turn reasons (modern rules) are off, shown or warned
  by the Enforce settings; incapacitated and raging are off, warned or refused by their own settings; missing
  components are refused; a two-handed weapon with a shield is refused when *Check two-handed* is on (off by default).
  Generic actions, and Midi QOL World's doors and objects, follow the same Enforce settings: display only lets them run,
  warn asks.
- **Attack and action limits.** How many actions, bonus actions, reactions and Attack-action attacks a creature has
  are numbers on effects (`flags.midi-qol.actions.actionsMax`, `bonusActionsMax`, `reactionsMax`, `attacksMax`,
  starting at 1; 0 means none). Midi QOL Content's Extra Attack overlays raise `attacksMax` to 2, 3 or 4, and its Slow
  holds it at 1 and takes the reaction ([FLAGS](https://github.com/tposney/midi-qol/blob/midi-next/FLAGS.md#action-and-attack-limits)).
- **Strikes.** An attack activity can make each of its attacks a strike of its own, with its own use and card (an
  activity setting, used by Midi QOL Content's Eldritch Blast and Scorching Ray). The owner is asked how to share
  the strikes when there are fewer targets than strikes, and again when a struck creature drops.
- **Movement.** A movement budget with Dash and Disengage and standing from prone; not checked, shown (the default),
  warned or refused by setting.
- **Opportunity attacks** (with the *Opportunity attacks* setting, off by default) are offered as a creature leaves
  reach: the move stops at that point until the reaction is answered.
- **Hands.** A creature's weapon sets: what is in the main hand and the off hand. An attack is made as the weapon is
  held (versatile two-handed when the off hand is free). With *Free object interaction* on (off by default),
  switching sets costs what the rules say (a shield the action; one weapon free with an attack; otherwise the object
  interaction); otherwise switching is free. A thrown weapon leaves the hand until
  picked up. A rule can make a creature drop what it holds (Command, Fear): it is unequipped, or with Midi QOL World
  put on the ground beside the creature.
- **Generic actions** from the token HUD: Hide, Search, Stabilize, Help, Grapple, Shove and Escape; a grappler's move
  drags the grappled creature. With Midi QOL World, doors, locks and traps too. The free object interaction is
  tracked with its setting on (off by default). A creature with `flags.midi-qol.hide.plainSight` can
  hide anywhere, even in an enemy's sight (Hide in Plain Sight).
- **What hiding does** is the *Hidden* setting. *The Invisible condition (2024 rules)*, the default for a new world:
  a creature that hides has the Invisible condition while it stays hidden, for every other creature alike, its allies
  included. *Per observer* (what 14.7 did, and what a world coming from 14.7 keeps): the hider is hidden from each
  creature that doesn't perceive it, on the map and in the unseen attacker and target rules; its allies still see it.
  *Per observer, on the map only* leaves the attack rules alone, *Per observer, with passive Perception* is a house
  rule (a passive Perception of at least the hide's DC perceives it), and *Perceptive* leaves it to that module.
  A module can replace the whole of this through the perception service.
- **Multiattack.** midi reads a creature's Multiattack text (English) into a plan where it can, opens it when Multiattack is used, and
  counts the attacks made as part of it. The GM can edit a plan.
- **Legendary and lair actions** are offered to the GM at the right points of the round.
- **Readied actions.** A use can pay its cost now and wait for its trigger, across turns and reloads (the Ready
  action itself is the [Readied Actions](https://github.com/tposney/readied-actions) module). The readier
  must perceive the creature (midi's senses), and a mover must be on its level. Triggers include a creature moving
  within a distance (asked before its first step there), and a creature being attacked (released at the attacker);
  a move trigger can watch a place instead of the readier. A forced move or teleport across a readied distance is
  asked about once it lands, not stopped.
- **A turn checklist** when a player's turn starts in combat (a player setting, on by default; not with midi's hub
  as their HUD): what is asked of them, readied uses, concentration, effects
  ending, what is unspent.

### 3. The hub (optional)

A bar docked at the bottom or a window, per player. Foundry's hotbar stays the default.

- The active weapon set's hands lead the bar (after an NPC's Multiattack); other sets are a click away beside them.
- Tabs: Weapons, Spells, Features, Items, Actions, Resources, Choices (when the creature has some), and Around me (a
  table setting, off by default).
- One button per item, its choices in a menu, filtered by cost (action, bonus action, reaction, legendary). A weapon
  set's button uses its first attack. A skill button's hover shows its total, bonuses and advantage with their
  sources.
- Built as Foundry's own applications: a right-click menu (remove from the bar, hide), buttons that drag onto the
  hotbar, sheets and the canvas, Escape and number keys as keybindings (Configure Controls; the number keys with the
  *Hub keys* player setting on), and a double click on
  the portrait opens the actor's sheet.
- **An inbox**: saves, reactions and other requests answered in place with their countdowns, and what this player is
  waiting on from others.
- Hovering a use rings its valid targets and previews range, cover, advantage and (where the GM allows) the chance
  to hit.
- **Click to attack** (a table setting, off by default): pick an attack, then click its target.
- Out of combat: light sources with time left, and exploration actions.

HUDs are roles (the action bar, the party, the turn order) that modules can fill, chosen in midi's **Turn HUD**
setting. Other options:

- **[Midi QOL DAS HUD](https://github.com/tposney/midi-das-hud)**, a separate module released with midi-next: a port of
  Darshyne's DAS · Combat UI onto midi's turn model, with an action bar (tabbed actions, weapon sets, the d20 panel,
  end turn with the movement ring), party portraits and an initiative strip. What it shows comes from midi: actions,
  bonus actions and reactions, movement and attacks left, and why something is greyed out. The party column marks a
  player away (AFK) and can whisper to a character's players. It is adapted from DAS ·
  Combat UI under its MIT licence, and is not made or endorsed by Darshyne.
- **Argon Combat HUD** (with its dnd5e module) as the action bar, greyed with midi's reasons, its weapon sets being midi's hands.

### 4. Prompts and waiting

- **Fewer dialogs.** Reactions, and the offers made when something happens to a creature (a module's included), come
  as one prompt per player per event, with a section per creature and a row per choice. A roll's optional bonuses have
  their own prompt, a row per bonus, in place of the old one-button-per-bonus dialog.
- **Offers that can't change the result** (where the player can see the AC or DC) **aren't made**, unless the GM turns
  on *Show every bonus offer*.
- **Standing choices** per bonus or reaction: Always, Never, Ask on a critical, Next roll only.
- **Remembered answers.** A choice's earlier answer is offered first; "Choose this automatically next time" skips the
  question. Hold P while using an item to be asked again.
- **Deadlines.** A request with a time-out shows a countdown the player can pause (the player save time-out is off by
  default). The GM can answer for a player (on by default), and a disconnect or time-out has a defined result.
- **Cards say who they are waiting for.** For a player's attack, damage or utility roll the GM can roll for them, in
  the player's own open dialog, or cancel the use. Each prompt asked of a player is listed among the player waits; the
  GM can use its default answer (a form prompt can also be closed).
- **The GM's hold** (none by default: points the GM sets for the world or an actor, while a GM is connected). A use can
  stop after its attack, saves or damage roll, or before its effects, for the GM to change the outcome and release it.

### 5. Understanding what happened

- **Rolls explained** on the card: each term named, the sources of a combined bonus, where advantage came from, and
  bonuses added after the roll named (every change after the roll is available to modules through `MidiQOL.why`).
- **Reveal policy**: what players see of AC, DCs, hit or miss and save results comes from one policy.
- **A combat record**: what happened since your last turn, shown in the hub (this session only).
- **Creature knowledge**: what the party has learned about a creature in a combat (an AC range from hits and misses,
  an HP range from kills, saves, resistances and condition immunities seen), shown in the hub and on hover. The active
  GM records it in a GM-only world compendium (`world.midi-qol-creature-knowledge`), kept across sessions; each player
  is sent it, with the AC range and resistances only as the reveal policy allows. Creatures a player owns aren't
  recorded.
- **Effects that declare visuals** (duplicates, blur, glow, shield, shimmer) show them on the token; animations and
  sounds are driven from one set of cues.

### 6. Areas and movement

- **Barriers.** An area can stop creatures, sight or sound with real walls for as long as it lasts. A wall can have a
  side that affects those near it: the caster is asked which. Midi QOL Content's overlays use this for Wall of Force,
  Forcecage, Wall of Stone and Wall of Fire.
- **Lingering areas** with rules for entering, leaving, moving through, and starting or ending a turn in them, and
  areas that move (Midi QOL Content's Moonbeam and Cloud of Daggers).
- **A creature inside another** (swallowed, engulfed) is carried by it and put beside it when freed.
- **Target conditions**: an activity can say who it may target ("if it is undead"), applied to chosen targets,
  areas and target confirmation alike.

### 7. Rules

Most of midi's optional rules (flanking, nearby foes, invisible attackers, critical saves, active defence…) are
separate units with their own settings, switched live, which a module can replace. A few (challenge mode armour,
condition rules, raging, vitality, max DR) are policies: they can be switched off but not replaced. Other optional
settings (range checks, cover, distance with height…) are still plain settings. Only creatures make a flank: an Item
Piles pile, a vehicle, a hidden token or an object's stand-in doesn't count as a flanking ally.

### 8. Robustness

- **A use lives on its chat card**, so in most cases it continues after a reload on the client that started it;
  other clients can read it from the card.
- **Closer to dnd5e.** midi works on dnd5e's own activity classes, applies damage with dnd5e's `applyDamage` (its hooks
  fire; midi passes the totals it calculated), and posts damage as dnd5e damage messages.
- **Failures are named.** Most services skip a module's provider that throws and list it in the TroubleShooter. The
  TroubleShooter's Automation tab lists what automates the automated items of the world's actors and the scene's
  unlinked tokens, and the registered overlays.

### Automation you already have: the aim is that it keeps working

The intention is that automation written for midi-qol 14.6 or 14.7 keeps working with midi-next, with nothing to
convert before trying the alpha. That is a goal, not a promise: midi's own items and tests have been run against it,
but many interactions with other modules, macros and worlds have not been looked at, and some will behave
differently.

What midi-next sets out to keep:

- **Cauldron of Plentiful Resources (CPR), Coven's Automation Toolkit (CAT)** and other automation modules built
  on midi's macros, hooks and API. midi-next is designed not to replace their items or override them with its own:
  where an item carries such a module's automation, midi's overlay for that item is meant to stand down.
- **Your own macros**: item macros, activity macros, onUse macros, DamageBonusMacros, macros run from effects. An
  item's stored onUse macro table is read as rules for now and should be converted before 14.22 (an item's *Convert to
  rules*).
- **Your items and effects**: `flags.midi-qol.*` effect flags, `OverTime` effects, optional bonuses, activity
  settings (other activity, Trigger Activity, region settings, conditions).
- **Module integrations**: the `midi-qol.*` hooks, the `MidiQOL` API and `MidiQOL.socket()`, for now: the step hooks
  end in 14.21 or 14.24, and some API members nothing was found using were removed in 14.20 (see Deprecations).
- **Most of your settings** (two are gone: see below).

Most things on their way out warn in the console and are removed in a later release (14.21, 14.22 or 14.24); a few
unused ones were removed in 14.20 without a warning (see
[Deprecations](https://github.com/tposney/midi-qol/blob/midi-next/docs/Deprecations-2026-12-03.md)). Until then the aim
is that a module needs an update only to *use* what is new (services, steps, rules).

If something that works on 14.7 doesn't on the alpha, please report it: reports are how these gaps get found.

### What is gone or different

- 14.7's dialog with one button per optional bonus: bonuses and reactions are rows to tick and apply together.
- The settings *Add item on use macro to sheet* (on-use macros are always on) and *Chat card updates*.
- `flags.midi-qol.deathSaveBonus` and `concentrationSaveBonus` set directly on an actor (an effect using either still
  works).
- midi's own activity classes: midi's behaviour is on dnd5e's (`MidiQOL.activityTypes.MidiActivityMixin` is
  deprecated).
- Some workflow and API members nothing was found using, removed without a warning (listed in Deprecations).
- Sample items that Cauldron of Plentiful Resources automates as fully were removed from midi's samples in 14.x. Midi
  QOL Content's overlays and samples now cover some of them (Lay on Hands, Moonbeam, Spirit Guardians, Sanctuary, Toll
  the Dead, Warding Bond, Shining Smite) on items CPR hasn't automated.

## midi-qol 14.x (the current release)

### Which version

| midi-qol | Foundry | dnd5e | Branch |
|---|---|---|---|
| 14.7.x | 14 | 6.1 | `dnd5e-6.1` |
| 14.6.x | 14 | 6.0 | `dnd6` |
| 14.0.x | 14 | 5.3 | `v14` |
| 13.0.x | 13 | 5.2.4 to 5.3 | `v13` |

14.7.0 was released on 2026-11-18 and needs dnd5e 6.1 and DAE 14.6.10. 14.6.14 is the last 14.6 release: from 14.7.0 midi-qol is for dnd5e 6.1 or later. Foundry's update check offers 14.7.0 to a dnd5e 6.0 world, with a warning that it needs dnd5e 6.1; to stay on dnd5e 6.0, install 14.6.14 from its own manifest: `https://github.com/tposney/midi-qol/releases/download/v14.6.14/module.json`

### Documents

Each document is kept per version line; pick the one for your midi-qol.

| Document | What it covers | By version |
|---|---|---|
| **README** | Installing, the settings reference, the features guide, optional rules, troubleshooting | [midi-next](https://github.com/tposney/midi-qol/blob/midi-next/README.md) · [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/README.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/README.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/README.md) · [13](https://github.com/tposney/midi-qol/blob/v13/README.md) |
| **Getting Started** | A first setup, step by step | [midi-next](https://github.com/tposney/midi-qol/blob/midi-next/Getting%20Started.md) · [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/Getting%20Started.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/Getting%20Started.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/Getting%20Started.md) · [13](https://github.com/tposney/midi-qol/blob/v13/Getting%20Started.md) |
| **Macros** | The macro writer's reference: onUse macros, the workflow, token sets, damage, the `MidiQOL` API | [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/MACROS.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/MACROS.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/MACROS.md) · [13](https://github.com/tposney/midi-qol/blob/v13/MACROS.md) |
| **Flags** | Every `flags.midi-qol` key an effect can set | [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/FLAGS.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/FLAGS.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/FLAGS.md) · [13](https://github.com/tposney/midi-qol/blob/v13/FLAGS.md) |
| **Workflow flowchart** | The steps of a use, from targeting to effects | [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/docs/flowchart.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/docs/flowchart.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/docs/flowchart.md) · [13](https://github.com/tposney/midi-qol/blob/v13/docs/flowchart.md) |
| **Workflow fields** | What a workflow holds and when each field is set | [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/docs/workflowfields-2026-11-17.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/docs/workflowfields-2026-10-30.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/docs/workflowfields-2026-02-01.md) · [13](https://github.com/tposney/midi-qol/blob/v13/docs/workflowfields-2026-02-01.md) |
| **Changelog** | What changed in each release | [14.7](https://github.com/tposney/midi-qol/blob/dnd5e-6.1/Changelog.md) · [14.6](https://github.com/tposney/midi-qol/blob/dnd6/Changelog.md) · [14.0](https://github.com/tposney/midi-qol/blob/v14/Changelog.md) · [13](https://github.com/tposney/midi-qol/blob/v13/Changelog.md) |

### Migrating to 14.7 (macro writers and module authors)

- [Migrating to midi-qol 14.7: TokenDocuments and dnd5e 6.1](Token-Sets-Document-Mode): what changes in 14.7.0, 14.8.0 and 14.9.0, what each hook is given, and what to change.
- What each module needs to change: [CAT](Token-Survey-CAT), [CPR](Token-Survey-CPR), [Gambit's Premades](Token-Survey-Gambits), [MISC](Token-Survey-MISC), [ddb-importer](Token-Survey-DDB-Importer) and [other modules](Token-Survey-Other-Modules).

In short: workflow token sets and target hooks still give canvas Tokens on 14.7.0, and give TokenDocuments from 14.8.0. To see now how your code behaves on 14.8.0, run this as a GM in a test world (it reloads every client):

```js
await MidiQOL.setTokenDocumentSets(true);    // TokenDocuments, as 14.8.0
await MidiQOL.setTokenDocumentSets(false);   // canvas Tokens, the 14.7.0 default
```

## Related modules

- [DAE (Dynamic Active Effects)](https://github.com/tposney/dae): required by midi-qol.
- [Coven's Automation Toolkit (CAT)](https://github.com/chrisk123999/covens-automation-toolkit): needed by the midi-qol sample items that say so; its CatKit applies automations to items.
- [Cauldron of Plentiful Resources (CPR)](https://github.com/chrisk123999/chris-premades): automations for most spells, features and items, including those midi-qol's sample items no longer cover.

## Help and bug reports

- [Issues](https://github.com/tposney/midi-qol/issues). Include the Troubleshooter export (midi-qol settings menu) or your exported midi-qol settings; neither contains world data.
- [Discord](https://discord.gg/Xd4NEvw5d7).
