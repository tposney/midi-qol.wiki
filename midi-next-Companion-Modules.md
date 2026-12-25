# midi-next: companion modules

midi-next is kept to the engine. What not every world needs is in separate modules, each released with midi-next and
each needing midi-qol 14.20.0 or later. Start: [midi-next](midi-next).

None is released yet; the source of each is public on GitHub unless noted.

| Module | What it supplies | Without it |
|---|---|---|
| **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** (`midi-qol-editor`) | The **item view**: one window for everything an item does (its activities, effects and rules) read as sentences. An activity's attack, save, damage, targeting and effects in words, edited in place from the sentence; a rule edited as the outline of its keys in the inspector; overlays shown as the item they make; recipes; your own named terms; an Automation tab. The view has three zones: an outline of the item's sections, the reading column, and an inspector for the part selected (a rule's steps in its sentence's order). On an item sheet's Midi rules tab, Edit or a rule clicked opens the item view at that rule. Each rule's last runs are shown, naming the use's choices. See [Authoring and overlays](midi-next-Authoring-and-Overlays#where-you-edit). | Rules are edited on each sheet, one document at a time: an activity's **Rules** tab, an item's or effect's Midi QOL settings, as a form or sentences. Activities are edited on dnd5e's sheet |
| **[Midi QOL Content](https://github.com/tposney/midi-qol-content)** (`midi-qol-content`) | The compendiums: **MidiQOL Sample Items** (automated items, written as rules), **MidiQOL SRD Items** (a proof of concept: the SRD cantrips and 1st- to 3rd-level spells, many automated with rules only, the rest as dnd5e ships them; and dnd5e's 2024 class features with this module's overlays made part of them), **MidiQOL Overlays** (70 overlays that automate the book's items in place: metamagic, barriers, Weapon Mastery, Extra Attack, the Monk's Focus, Stunning Strike and Empowered Strikes, Sentinel, Polearm Master, Swallow, Engulf...) and **Midi Active Effects**. Recommended by midi-qol | No sample items or overlays; midi's engine and your own rules work the same |
| **[Midi QOL World](https://github.com/tposney/midi-qol-world)** (`midi-qol-world`) | World generic actions on midi's reach, sight and action rules: looting the fallen (with Item Piles or its own window), items on the ground (an item midi's rules make a creature drop lands on a free square beside it), containers and carried containers with locks and traps, spiking doors shut, attackable doors and chests (hit points, damage threshold and default Pick and Force DCs as settings), pickpocketing (a handful of coins or a small item; a failure offers the target its reaction), sending items to another character, and **objects with rules** (a lever that opens a door, something to examine or read, a trap) | No world objects; creature generic actions in midi itself (Hide, Search, Grapple, Shove, Help, doors) are unaffected; a dropped item is only unequipped |
| **[Midi QOL DAS HUD](https://github.com/tposney/midi-das-hud)** (`midi-das-hud`) | A turn HUD adapted from Darshyne's DAS · Combat UI (MIT; not made or endorsed by Darshyne): action bar, party portraits and initiative strip on midi's action economy and movement. Chosen in midi's **Turn HUD** setting | midi's own hub (optional), Argon Combat HUD, or Foundry's hotbar |
| **Midi QOL Roll Statistics** (`midi-roll-stats`, not public yet) | Attacks, hits, criticals, damage, healing, kills, saves, concentration and death saves, per creature and per player, for the session and all time, from midi's statistics service | No statistics window |
| **Encounter Chronicle** (`encounter-chronicle`, not public yet) | Combat recaps: a battle report when a combat ends (outcome, MVP, awards, damage chart, timeline, an optional AI-written chronicle), a history of past fights and each character's career figures. Creature knowledge is midi's own, not this module's | No recaps; midi still records and shows creature knowledge |
| **[Readied Actions](https://github.com/tposney/readied-actions)** (`readied-actions`) | The Ready action: choose what to do and what sets it off, hold a readied spell with concentration, and get a prompt when the trigger happens. Its triggers are midi's (`deferredTriggers`) | No Ready action to choose from the token HUD or sheet |
| **[Midi QOL Setup Wizard](https://github.com/tposney/midi-qol-setup-wizard)** (`midi-qol-setup-wizard`) | A step-by-step first setup: the modules, how automated the table is (midi's profiles), which features are on. Version 14.20.0 and later is for midi-next, released on its own line (`latest-midi-next`); version 1.x is for earlier midi-qol 14.x | Settings are set in midi's configuration window |

## How they fit

- Each companion uses midi's public API (services, rules, generic actions, the HUD registry), except Midi QOL Editor,
  which reads midi's internals and is released in step with midi.
- Midi QOL World provides midi's `itemDrop` service: without it a dropped item is unequipped, with it the item is
  put on the ground.
- Rules written with Midi QOL Editor are ordinary rules: a world without it runs them, and shows and edits them on
  the sheets.
- Midi QOL World's objects use the same rules as items ([Rules](midi-next-Rules#an-object-in-the-world-midi-qol-world-a-lever));
  with Midi QOL Editor active an object's rules open in the item view, else in the object's Midi QOL settings.
