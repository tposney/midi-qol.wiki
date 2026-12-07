# midi-next: authoring items, and overlays

How to build an automated item in the editor, and how overlay items automate the book's items without replacing
them. What an item can say: [Item specification](midi-next-Item-Specification). Start: [midi-next](midi-next).

## Authoring an item

### Where

An item's sheet has an **Automation** section. It reads out everything midi automates on the item, and **Edit**
opens the editor: one window for the whole item, with a part for the item, each activity and each effect.

The editor is for GMs unless the world allows players (world setting *Players can edit entries*). The view it opens in (Sentences,
Form, JSON) is remembered.

### From nothing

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

- The Automation section on the sheet is the summary a player sees.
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
- On an item's sheet, in the Automation section: **Default**, **Enable** or **Disable** for that item, whatever
  the world says.

### One automation per item

An overlay or rule stands down when the item is already automated: by its own entries, a macro, Coven's Automation
Toolkit, or Cauldron of Plentiful Resources. The sheet says which is in use, and the TroubleShooter's Automation
tab lists them all.

When several overlays match an item, one stands: the world's own overlay items, then compendiums the GM marked,
then modules', then midi's. Load order doesn't matter.

### midi's Overlays compendium

*MidiQOL Overlays* holds 33 overlays, in folders as the sample items (Spells by level, Features, Monster Features).
Among them:

- **Barriers**: Wall of Force, Forcecage, Wall of Stone, Wall of Ice, Wall of Fire, Wall of Thorns.
- **Areas that linger or move**: Moonbeam, Cloud of Daggers, Spirit Guardians.
- **Conditions ended**: Heal, Mass Heal, Power Word Heal, Lesser Restoration, Lay on Hands, Restoring Touch.
- **Chains and leaps**: Chain Lightning, Chromatic Orb, Superior Hunter's Prey, Words of Creation.
- **Metamagic**: Careful, Distant, Empowered, Extended, Heightened, Quickened, Seeking, Subtle, Transmuted and
  Twinned Spell.
- **Others**: Channel Divinity (Turn Undead, Sear Undead), Swallow, Engulf.

Nothing needs importing: with the setting on, the world's matching items are overlaid.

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
- Stored formats may change during the beta; overlays saved during the alpha may need saving again.
