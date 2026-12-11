# midi-next: authoring items, and overlays

How to build an automated item, and how overlay items automate the book's items without replacing them. What you
see when editing depends on whether **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** is active
([companion modules](midi-next-Companion-Modules)). What an item can say: [Item specification](midi-next-Item-Specification). Start: [midi-next](midi-next).

## Authoring an item

### Where you edit

| | midi-qol alone | with Midi QOL Editor |
|---|---|---|
| What the sheet shows | a summary of the item's rules in words, on dnd5e's item, activity and effect sheets; on item and container sheets a **Midi rules** tab, where a rule clicked opens it for editing | the same; the Midi rules tab's Edit, or a rule clicked, opens the item view at that rule |
| Where rules are edited | on each document: an activity's **Rules** tab; an item's or effect's **Midi QOL settings** (header menu → Rules). One document at a time, as a form or as sentences | the **item view**: one window for the whole item, a part for the item, each activity and each effect, as sentences, a form or JSON |
| The activity itself (its roll, targeting, damage, effects) | dnd5e's activity sheet | the activity card in the item view: the activity read as a sentence and edited in place |
| Recipes, named terms, overlays shown as the item they make, the Automation tab | not available | yes |

Both store the same data: an item made with the Editor runs, and can be edited on the sheets, in a world without it.

Rules are for GMs unless the world allows players (world setting *Players can edit rules*). The Editor remembers the
view it opens in (Sentences, Form, JSON).

### From nothing (with Midi QOL Editor)

Without the Editor, make the activity on dnd5e's sheet and add rules on its Rules tab (and the item's and effects'
Midi QOL settings); the [Rules](midi-next-Rules) page shows the rules to write.

1. **Add what it does.** Pick what happens to the target: an attack, a save, a check, damage, healing, or nothing
   rolled. midi creates the dnd5e activity.
2. **Set the targeting.** Choose a preset (one creature, several, yourself, touch, an area at a point, a cone or
   line from you, an emanation, a lingering area) and fill its chips: range, size, how many.
3. **Fill the branches.** On a hit, on a miss, if it fails, if it succeeds: damage, healing, and **+ effect**, which
   offers conditions, the item's own effects and common new ones (speed halved, an AC bonus, advantage on…), with a
   duration and a repeat save.
4. **Set the basics.** Activation, duration, concentration, uses and recharge, spell scaling.
5. **Add anything else as entries**, on the item, the activity or the effect it belongs to. **Recipes** add common
   patterns: extra damage on a hit, a save each turn, a roll bonus offered to the player, shared damage, a button to
   break free.

### Where an entry goes

| The behaviour… | Put the entry on |
|---|---|
| happens during this activity's use | the activity |
| applies to anything its owner does (a feat, a class feature) | the item, with *who*: its owner |
| applies while a creature has an effect | the effect |
| follows this activity ("then use…") | the activity's Then line |

### From an item with a macro

- The editor shows the item's onUse macros as phrases, so the item is readable before anything changes.
- Replace what data can say with entries; keep the remainder as "run ⟨the item's macro⟩".
- `OverTime` effects and Trigger Activity settings need no conversion: they already read as entries.
- An item automated by CAT or CPR is described in the same window, and is left to that module.

### Checking

- The rules summary on the sheet is what a player sees.
- `MidiQOL.preview(activity, targets)` says what a use would do; the card of a real use explains each roll.
- The TroubleShooter's **Automation** tab lists, per actor, what automates each item and why a rule or overlay
  doesn't apply.

## Overlays

### What an overlay is

An overlay is an item that says how a book's item differs when automated. It is matched to items by identifier
(with ruleset and type), and applies to every matching copy in the world: the SRD's, a book's, an imported
character's. The item itself is not replaced, so its description, source, preparation and uses are untouched.

An overlay can carry:

| Part | How it reaches the item |
|---|---|
| Entries, on the item, an activity or an effect the base has | as a rule: nothing is written to the item |
| An effect or activity the base lacks | added to the item once |
| Changed fields of the item or of an activity the base has | as changes of a marker enchantment: nothing of the item's own data is written |

An item an overlay has acted on carries a **marker enchantment** named after the overlay ("Wall of Fire (overlay)"),
visible among the item's enchantments, recording the overlay and its version.

- **Disable the marker** and what it added and changed is suppressed.
- **Delete the marker** and what it added is removed.
- **A new version** of the overlay replaces what the old one added.

### Turning overlays on and off

- World setting **Overlay items** (on by default): whether overlays apply at all.
- In an item's Midi QOL settings (or Midi QOL Editor's item view): **Default**, **Enable** or **Disable** for that item, whatever
  the world says.

### One automation per item

An overlay or rule stands down when the item is already automated: by its own entries, a macro, Coven's Automation
Toolkit, or Cauldron of Plentiful Resources. The sheet says which is in use, and the TroubleShooter's Automation
tab lists them all.

When several overlays match an item, one stands: the world's own overlay items, then compendiums the GM marked,
then modules', then midi's. Load order doesn't matter.

### Overlays and CAT's Mass Apply

CAT doesn't know an overlay automates an item, so its Mass Apply would count an overlaid item as one with an
automation *available* and replace it (with CPR's, say), and the overlay would stand down. midi guards against that:

- An item an overlay automates is marked **Ignore item** in CAT (CAT's own flag, shown in its medkit). Mass Apply
  leaves it alone.
- Applying an automation to that one item from CAT's medkit still works: the item becomes CAT's, the overlay stands
  down, and midi's mark goes.
- Untick **Ignore item** on an item to let Mass Apply replace it: midi doesn't tick it again.
- The world setting **Protect overlaid items from CAT's Mass Apply** (on by default) turns the guard off; midi then
  unticks the items it ticked (not ones you ticked yourself).

What would make this CAT's own (for CAT's author): a registered automation that names the document to apply apart from
its registry key (an `applyUuid` that `prepareItemUpdate` uses when present). midi could then register each overlay as
a CAT automation of the base item it overlays: CAT would count overlaid items as automated (current until the
overlay's version changes), offer the overlay next to other sources by priority, and switch an item between an overlay
and another automation in its medkit.

### The Overlays compendium (Midi QOL Content)

*MidiQOL Overlays*, in [Midi QOL Content](https://github.com/tposney/midi-qol-content), holds 70 overlays, in folders as
the sample items (Spells by level, Classes, Feats, Equipment, Monster Features). Among them:

- **Barriers**: Wall of Force, Forcecage, Wall of Stone, Wall of Ice, Wall of Fire, Wall of Thorns.
- **Areas that linger or move**: Moonbeam, Cloud of Daggers, Spirit Guardians.
- **Conditions ended**: Heal, Mass Heal, Power Word Heal, Lesser Restoration, Lay on Hands, Restoring Touch.
- **Chains and leaps**: Chain Lightning, Chromatic Orb, Superior Hunter's Prey, Words of Creation.
- **Metamagic**: Careful, Distant, Empowered, Extended, Heightened, Quickened, Seeking, Subtle, Transmuted and
  Twinned Spell.
- **Class features**: Extra Attack, Two Extra Attacks, Three Extra Attacks (each raises the Attack action's attacks),
  the Monk's Focus (Flurry of Blows grants its Unarmed Strikes), Stunning Strike, Empowered Strikes, Agonizing Blast
  (the cantrips it improves, a setting).
- **Feats and features**: Weapon Mastery, Sentinel, Polearm Master, War Caster, Protection, Interception, Speedy.
- **Spells and items**: Compelled Duel, Haste, Counterspell, Dispel Magic, Remove Curse, Dimension Door, Dispel Evil
  and Good, Cloak of Displacement, Shield of the Cavalier.
- **Monster features**: Swallow and Engulf (one overlay for every creature, with creature settings), the Flames of
  Flaming Sphere's sphere, lycanthrope bites, Ghoul claws and others.
- **Others**: Channel Divinity (Turn Undead, Sear Undead).

Nothing needs importing: with the setting on, the world's matching items are overlaid.

The same module's *MidiQOL SRD Items* compendium (a proof of concept) keeps dnd5e's own item for a spell an overlay
already automates (Moonbeam, Lesser Restoration), and its Class Features are dnd5e's 2024 features with this module's
overlays made part of them (whole items; the overlay is switched off for them). Midi QOL Content's overlays have
priority 100, below other modules' (200), compendiums the GM marked (300) and the world's own overlay items (400).

### Making an overlay

**From an item you changed** (the usual way):

1. Take an item that came from a compendium (it must have a base to compare with, and an identifier).
2. Edit it until it does what you want: entries, effects, activities, fields.
3. In the sheet's header menu choose **Save as overlay** (GM only).

midi saves the difference from the base as an overlay item in the world: the changed entries; an effect or activity
the base has, as a stub with its entries; one the base lacks, whole; changed fields as changes. Saving again for the
same identifier updates that overlay and raises its version.

- A difference that is a list (damage parts, properties) can't be one change: midi names those paths instead of
  dropping them silently.
- If the base item changes after the overlay was saved, the TroubleShooter reports it.

**By hand**: an overlay is an ordinary item with this flag, and whatever entries, effects and activities it adds.

```json
"flags": { "midi-qol": { "overlay": {
  "identifier": "wall-of-fire",
  "rules": "2024",
  "version": "2",
  "changes": [
    { "key": "system.activities.dnd5eactivity000.regionBarrier.enabled", "value": "true", "type": "override" },
    { "key": "system.activities.dnd5eactivity000.regionBarrier.sideDepth", "value": "10", "type": "override" }
  ]
} } }
```

- `identifier`, `rules`: which items it matches. The overlay's own `system.identifier` is something else
  (`wall-of-fire-overlay`), so it never matches itself.
- `version`: raise it and the items already overlaid are brought up to date.
- `changes`: `name`, `system.<path>` or `system.activities.<id>.<path>`; values that are text, numbers or yes/no.
- `itemIds` (an item's id, or `<actor id>.<item id>`) or `hasActivities` (activity ids) narrow it to particular items:
  the Flames overlay applies only to Flaming Sphere's sphere. An identifier that is a copy leftover (`feature`,
  `new-item`) is matched only by an overlay narrowed this way.
- An overlay effect flagged `overlayRole: true`, with the id of the base item's effect, adds its rules to that effect
  rather than adding an effect (Swallow, Engulf).
- Settings that differ by creature: a `configSpec` field's `byCreature` values (by the creature's id or identifier);
  another source's creatures: `MidiQOL.rules.registerCreatureSettings`, or an overlay-pack item with
  `flags.midi-qol.creatureSettings`.
- Name it "⟨item⟩ (overlay)".

### Overlay compendiums

| Who | How |
|---|---|
| A GM | right-click an Item compendium: **Holds midi overlays** |
| A module | mark the pack in the manifest (`"flags": { "midi-qol": { "overlays": true } }` on the pack), or call `MidiQOL.rules.registerOverlays(packId, moduleId)` |
| The world | overlay items in the world's Items directory apply as they are |

A marked compendium's overlays reach the items already in the world. An overlay dragged from a compendium into the
world's Items and left unedited is a copy: the compendium's stays in charge and stays current. Once edited, it is
the world's own and takes precedence.

### Overlay, rule or the item's own entries?

| You have… | Use |
|---|---|
| your own item, in your world or your module's pack | entries on the item |
| a book's item to automate, as data to share | an overlay in a compendium |
| a book's item to automate from a module's code | `MidiQOL.rules.register` |
| a homebrew change to a book's item, for one world | Save as overlay, kept in the world |

## Known gaps

- A barrier's side and its direction have no fields in the editor yet; the overlay sets them.
- An overlay can't change part of a list.
- Stored formats may change during the beta; overlays saved during the beta may need saving again.
