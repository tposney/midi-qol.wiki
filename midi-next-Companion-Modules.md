# midi-next: companion modules

midi-next is kept to the engine. What not every world needs is in separate modules, each released with midi-next and
each needing midi-qol 14.20.0 or later. Start: [midi-next](midi-next).

None is released yet; the source of each is public on GitHub unless noted.

| Module | What it supplies | Without it |
|---|---|---|
| **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** (`midi-qol-editor`) | The **item view**: one window for everything an item does (its activities, effects and rules) read as sentences and edited there. An activity's attack, save, damage, targeting and effects in words, edited in place; overlays shown as the item they make; recipes; your own named terms; an Automation tab. See [Authoring and overlays](midi-next-Authoring-and-Overlays#where-you-edit). | Rules are edited on each sheet, one document at a time: an activity's **Rules** tab, an item's or effect's Midi QOL settings, as a form or sentences. Activities are edited on dnd5e's sheet |
| **[Midi QOL Content](https://github.com/tposney/midi-qol-content)** (`midi-qol-content`) | The compendiums: **MidiQOL Sample Items** (automated items, written as rules), **MidiQOL Overlays** (59 overlays that automate the book's items in place: metamagic, barriers, Weapon Mastery, Sentinel, Polearm Master...) and **Midi Active Effects**. Recommended by midi-qol | No sample items or overlays; midi's engine and your own rules work the same |
| **[Midi QOL World](https://github.com/tposney/midi-qol-world)** (`midi-qol-world`) | World interactions on midi's reach, sight and action rules: looting the fallen (with Item Piles or its own window), items on the ground, containers and carried containers with locks and traps, pickpocketing, and **objects with rules** (a lever that opens a door, something to examine or read, a trap) | No world objects; creature interactions in midi itself (Hide, Search, Grapple, Shove, Help, doors) are unaffected |
| **[Midi QOL DAS HUD](https://github.com/tposney/midi-das-hud)** (`midi-das-hud`) | A turn HUD adapted from Darshyne's DAS · Combat UI (MIT; not made or endorsed by Darshyne): action bar, party portraits and initiative strip on midi's action economy and movement. Chosen in midi's **Turn HUD** setting | midi's own hub (optional), Argon Combat HUD, or Foundry's hotbar |
| **Midi QOL Roll Statistics** (`midi-roll-stats`, not public yet) | Attacks, hits, criticals, damage, healing, kills, saves, concentration and death saves, per creature and per player, for the session and all time, from midi's statistics service | No statistics window |
| **Midi QOL Setup Wizard** (`midi-qol-setup-wizard`) | A step-by-step first setup of midi's settings. Being updated for midi-next | Settings are set in midi's configuration window |

## How they fit

- Each companion uses midi's public API (services, rules, interactions, the HUD registry), except Midi QOL Editor,
  which reads midi's internals and is released in step with midi.
- Rules written with Midi QOL Editor are ordinary rules: a world without it runs them, and shows and edits them on
  the sheets.
- Midi QOL World's objects use the same rules as items ([Rules](midi-next-Rules#an-object-in-the-world-midi-qol-world-a-lever));
  with Midi QOL Editor active an object's rules open in the item view, else in the object's Midi QOL settings.
