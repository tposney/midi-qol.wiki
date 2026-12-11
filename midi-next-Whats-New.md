# midi-next: what's new

What a GM and players see in midi-next that midi-qol 14.7 doesn't do. Start: [midi-next](midi-next).

## In short

| | 14.x | midi-next |
|---|---|---|
| A feature with special behaviour | usually a macro | often a rule: data on the item, edited as sentences |
| Automating a book's item | a replacement item to swap in | an overlay: the book's item stays, the difference is added |
| A player's turn | midi resolves each use | midi tracks the turn: what is spent, what is left, what is legal, and why not |
| Prompts | one dialog per bonus or reaction | one prompt, with a deadline, answerable from a bar |
| A reload in the middle of a use | the use is lost | the use carries on from its chat card |
| A roll's total | the dice and a number | each term named, with where advantage came from |

## 1. Items automated with less code

- **Rules in words on every sheet**: dnd5e's item, activity and effect sheets show what midi automates as sentences;
  item and container sheets have a **Midi rules** tab for it, and clicking a rule opens it for editing. Rules are
  edited on each document (an activity's Rules tab, an item's or effect's Midi QOL settings) as a form or sentences.
- **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** (a companion module) changes what an author sees
  most: one window reads the whole item as rules text, the activities included. Each changeable part is a chip;
  clicking it opens only that part. The same data can be shown as a form or as JSON.

  > **When used** (an action), **target** ⟨one creature⟩ within ⟨60 ft⟩, who makes a ⟨Wisdom⟩ save against ⟨your spell DC⟩.
  > **If it fails:** deal ⟨1d8⟩ ⟨necrotic⟩ damage · ⟨+ effect⟩   **If it succeeds:** ⟨nothing⟩

- **No activity types to learn** (in Midi QOL Editor). The author picks what happens to the target (an attack, a save, a check, damage,
  healing, nothing rolled) and how it is targeted; midi makes the dnd5e activity underneath.
- **Some things that needed macros are now data**: metamagic, Ensnaring Strike, Spirit Guardians, Toll the Dead,
  Mirror Image, Warding Bond, Arcane Ward, Haste, Chain Lightning, Chromatic Orb's leap, Blessed Healer. Legendary
  Resistance and the Light property's extra attack need no JavaScript code. Not everything can be written as a rule:
  how much of the SRD can be has not been measured, and a rule can still run a macro for what data can't say.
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

## 2. The turn

- **Action economy.** Actions, bonus actions and reactions are spent, refunded and reset in one place. A use that
  isn't legal now says why (action used, one spell slot a turn, components, incapacitated, raging and casting, a
  two-handed weapon with a shield); each reason is ignored, shown, warned or refused by setting. World interactions
  (doors, objects) follow the same Enforce settings: display only lets them run, warn asks.
- **Attack and action limits.** How many actions, bonus actions, reactions and Attack-action attacks a creature has
  are numbers on effects (`flags.midi-qol.actions.actionsMax`, `bonusActionsMax`, `reactionsMax`, `attacksMax`,
  starting at 1; 0 means none). The Extra Attack overlays raise `attacksMax` to 2, 3 or 4; Slow holds it at 1 and
  takes the reaction ([FLAGS](https://github.com/tposney/midi-qol/blob/midi-next/FLAGS.md#action-and-attack-limits)).
- **Strikes.** An attack whose target count is its number of attacks (Eldritch Blast's beams) makes each strike its
  own use and card; the owner shares the strikes among the targets, and is asked again when a struck creature drops.
- **Movement.** A movement budget with Dash and Disengage and standing from prone; not checked, shown, warned or
  refused by setting.
- **Opportunity attacks** are offered as a creature leaves reach: the move stops at that point until the reaction
  is answered.
- **Hands.** A creature's weapon sets: what is in the main hand and the off hand. An attack is made as the weapon is
  held (versatile two-handed when the off hand is free). Switching sets costs what the rules say (a shield the
  action; one weapon free with an attack; otherwise the object interaction). A thrown weapon leaves the hand until
  picked up. A rule can make a creature drop what it holds (Command, Fear): it is unequipped, or with Midi QOL World
  put on the ground beside the creature.
- **Interactions** from the token HUD: Hide, Search, Stabilize, Help, Grapple, Shove, Escape, dragging a grappled
  creature, doors, locks and traps, the free object interaction. A creature with `flags.midi-qol.hide.plainSight` can
  hide anywhere, even in an enemy's sight (Hide in Plain Sight).
- **Multiattack.** midi reads a creature's Multiattack text into a plan where it can, opens it when Multiattack is used, and
  counts the attacks made as part of it. The GM can edit a plan.
- **Legendary and lair actions** are offered to the GM at the right points of the round.
- **Readied actions.** A use can pay its cost now and wait for its trigger, across turns and reloads (the Ready
  action itself is the [Readied Actions](https://github.com/tposney/readied-actions) module). The readier
  must perceive the creature (midi's senses), and a mover must be on its level. Triggers include a creature moving
  within a distance (asked before its first step there), and a creature being attacked (released at the attacker);
  a move trigger can watch a place instead of the readier. A forced move or teleport across a readied distance is
  asked about once it lands, not stopped.
- **A turn checklist** when a player's turn starts: what is asked of them, readied uses, concentration, effects
  ending, what is unspent.

## 3. The hub (optional)

A bar docked at the bottom or a window, per player. Foundry's hotbar stays the default.

- The active weapon set's hands start the bar; other sets sit beside it.
- Tabs: Bar, Weapons, Spells, Features, Items, Actions, Around me, Resources, Choices.
- One button per item, its choices in a menu, filtered by cost (action, bonus action, reaction, legendary). A weapon
  set's button uses its first attack. A skill button's hover shows its total, bonuses and advantage with their
  sources.
- Built as Foundry's own applications: a right-click menu (remove from the bar, hide), buttons that drag onto the
  hotbar, sheets and the canvas, number keys and Escape as keybindings (Configure Controls), and a double click on
  the portrait opens the actor's sheet.
- **An inbox**: saves, reactions and other requests answered in place with their countdowns, and what this player is
  waiting on from others.
- Hovering a use rings its valid targets and previews range, cover, advantage and (where the GM allows) the chance
  to hit.
- **Click to attack**: pick an attack, then click its target.
- Out of combat: light sources with time left, rests, exploration actions.

HUDs are roles (the action bar, the party, the turn order) that modules can fill, chosen in midi's **Turn HUD**
setting. Other options:

- **[Midi QOL DAS HUD](https://github.com/tposney/midi-das-hud)**, a separate module (not released yet): a port of
  Darshyne's DAS · Combat UI onto midi's turn model, with an action bar (tabbed actions, weapon sets, the d20 panel,
  end turn with the movement ring), party portraits and an initiative strip. What it shows comes from midi: actions,
  bonus actions and reactions, movement and attacks left, and why something is greyed out. The party column marks a
  player away (AFK) and can whisper to a character's players. It is adapted from DAS ·
  Combat UI under its MIT licence, and is not made or endorsed by Darshyne.
- **Argon Combat HUD** as the action bar, greyed with midi's reasons, its weapon sets being midi's hands.

## 4. Prompts and waiting

- **One prompt.** What a creature can do when something happens to it (reactions, bonuses, a module's offers) is one
  prompt per player with a row per choice. The old one-button-per-bonus dialog is gone.
- **Offers that can't change the result aren't made**, unless the player asks to see them all.
- **Standing choices**: always use this, never ask, remember for the turn.
- **Remembered answers.** A choice's earlier answer is offered first; "Choose this automatically next time" skips the
  question. In the hub, hold P while using it to be asked again.
- **Deadlines.** Every request has a countdown the player sees and can pause. The GM can answer for a player; a
  disconnect or time-out has a defined result.
- **Cards say who they are waiting for.** The GM can roll for a player, in the player's own open dialog, or cancel
  the use. Every prompt asked of a player is listed among the player waits; the GM can use its default answer or
  close it.
- **The GM's hold.** A use can stop after its attack, saves or damage roll, or before its effects, for the GM to
  change the outcome and release it.

## 5. Understanding what happened

- **Rolls explained** on the card: each term named, the sources of a combined bonus, where advantage came
  from, what changed after the roll.
- **Reveal policy**: what players see of AC, DCs, hit or miss and save results is one policy.
- **A combat record**: what happened since your last turn.
- **Creature knowledge**: what the party has learned about a creature in combat (an AC range from hits and misses, an
  HP range from kills, saves, resistances and condition immunities seen), shown in the hub and on hover. The active GM
  records it in a GM-only world compendium (`world.midi-qol-creature-knowledge`), kept across sessions, and each player
  is sent what the reveal policy allows. The party's own creatures are never recorded.
- **Effects show on tokens**; animations and sounds are driven from one set of cues.

## 6. Areas and movement

- **Barriers.** An area can stop creatures, sight or sound with real walls for as long as it lasts (Wall of Force,
  Forcecage, Wall of Stone). A wall can have a side that affects those near it (Wall of Fire): the caster is asked
  which.
- **Lingering areas** with rules for entering, leaving, and starting or ending a turn in them, and areas that move
  (Moonbeam, Cloud of Daggers).
- **A creature inside another** (swallowed, engulfed) is carried by it and put beside it when freed.
- **Target conditions**: an activity can say who it may target ("if it is undead"), applied to chosen targets,
  areas and target confirmation alike.

## 7. Rules

midi's optional rules (flanking, nearby foes, invisible and hidden attackers, critical saves, active defence,
challenge mode armour and the rest) are separate units with their own settings, switched live, and replaceable by a
module's version. Only creatures flank: an Item Piles pile, a vehicle, a hidden token or an object's stand-in does not.

## 8. Robustness

- **A use lives on its chat card**, so in most cases it continues after a reload or on another client.
- **Closer to dnd5e.** midi works on dnd5e's own activity classes, applies damage through dnd5e, and posts damage as
  dnd5e damage messages.
- **Failures are named.** A module's provider that throws is skipped and listed in the TroubleShooter; the
  TroubleShooter's Automation tab lists what automates each item.

## Automation you already have: the aim is that it keeps working

The intention is that automation written for midi-qol 14.6 or 14.7 keeps working with midi-next, with nothing to
convert before trying the beta. That is a goal, not a promise: midi's own items and tests have been run against it,
but many interactions with other modules, macros and worlds have not been looked at, and some will behave
differently.

What midi-next sets out to keep:

- **Cauldron of Plentiful Resources (CPR), Coven's Automation Toolkit (CAT)** and other automation modules built
  on midi's macros, hooks and API. midi-next is designed not to replace their items or override them with its own:
  where such a module automates an item, midi's overlay for that item is meant to stand down.
- **Your own macros**: item macros, activity macros, onUse macros, DamageBonusMacros, macros run from effects.
- **Your items and effects**: `flags.midi-qol.*` effect flags, `OverTime` effects, optional bonuses, activity
  settings (other activity, Trigger Activity, region settings, conditions).
- **Module integrations**: the `midi-qol.*` hooks, the `MidiQOL` API and `MidiQOL.socket()`.
- **Your settings.**

Where something is on its way out the plan is a deprecation warning in the console, then removal in a later
release (14.21, 14.22 or 14.24; see [Deprecations](https://github.com/tposney/midi-qol/blob/midi-next/docs/Deprecations-2026-12-03.md)).
Until then the aim is that a module needs an update only to *use* what is new (services, steps, rules).

If something that works on 14.7 doesn't on the beta, please report it: reports are how these gaps get found.

## What is gone or different

- The *Bonus prompt* setting and its classic dialog.
- midi's own activity classes: midi's behaviour is on dnd5e's (`MidiQOL.activityTypes.MidiActivityMixin` is
  deprecated).
- Sample items that Cauldron of Plentiful Resources automates as fully were removed from midi's samples in 14.x;
  overlays now cover several of those spells and features for worlds without it.
