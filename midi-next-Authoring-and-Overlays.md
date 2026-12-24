# midi-next: automating items

There are two ways to automate an item, and they work side by side.

| | 1. An automated item | 2. An overlay |
|---|---|---|
| What it is | A whole item whose automation is part of it: its activities, effects and rules | An item that holds only how an existing item differs when automated |
| How it reaches a character | The item is given to the character, or swapped in for the one it has | Automatically: every item in the world with the matching identifier is automated where it is |
| What happens to the item the character has | It is replaced (when swapped in) | Nothing of its own is replaced: description, source, preparation and uses stay |
| Best for | Homebrew, and content you ship as items | The books' and the SRD's items already on characters |
| Kept up to date by | Coven's Automation Toolkit (CAT), when the item carries a version | itself: a new version of the overlay replaces what the old one added |

**1. An automated item.** You make the item and its automation is stored in it. This is the direct way, and the only
way for an item with no counterpart elsewhere.

- Build it in dnd5e's sheets, or in one window with Midi QOL Editor ([Authoring an item](#authoring-an-item)).
- **Recipes** save work: a recipe is a ready-made piece of automation (a save each turn that ends an effect, extra
  damage from the caster's hits) attached to your item and filled in with its settings ([Recipes](#recipes-with-midi-qol-editor)).
  They build overlays the same way.
- **Shipping it through CAT.** An item that carries a version string is an *automation* CAT can manage: CAT matches it
  to a character's item by identifier, ruleset and type, offers it in its medkit, and offers an update when the
  version in your compendium is higher than the one on the character. Your module registers its compendium with CAT
  as a source, which CAT ranks against other sources by priority ([Automated items and CAT](#automated-items-and-cat)).

**2. An overlay.** A parallel solution for items that already exist. Nobody swaps anything: with overlays on, every
matching item in the world is automated in place, and stays the book's item ([Overlays](#overlays)).

- An overlay stands down for an item that is already automated another way (its own rules, a macro, CAT, CPR), so the
  two ways don't collide ([One automation per item](#one-automation-per-item)).
- The same automation can be offered both ways: Midi QOL Content ships whole sample items and overlays.

Which to use: [Overlay, rule or the item's own entries?](#overlay-rule-or-the-items-own-entries)

What you see when editing depends on whether **[Midi QOL Editor](https://github.com/tposney/midi-qol-editor)** is active
([companion modules](midi-next-Companion-Modules)). What an item can say: [Item specification](midi-next-Item-Specification). Start: [midi-next](midi-next).

## Authoring an item

### Where you edit

| | midi-qol alone | with Midi QOL Editor |
|---|---|---|
| What the sheet shows | a summary of the item's rules in words, on dnd5e's item, activity and effect sheets; on item and container sheets a **Midi rules** tab, where a rule clicked opens it for editing | the same; the Midi rules tab's Edit, or a rule clicked, opens the item view at that rule |
| Where rules are edited | on each document: an activity's **Rules** tab; an item's or effect's **Midi QOL settings** (header menu → Rules). One document at a time: read as sentences, edited as an outline of each rule's keys | the **item view**: one window for the whole item, a part for the item, each activity and each effect, read as sentences; an activity edited from its sentence, a rule as the outline of its keys (or JSON) |
| The activity itself (its roll, targeting, damage, effects) | dnd5e's activity sheet | the activity card in the item view: the activity read as a sentence and edited in place |
| Rule templates, recipes, named terms, overlays shown as the item they make, the Automation tab | not available | yes |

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
5. **Add anything else as entries**, on the item, the activity or the effect it belongs to. **Rule templates** add common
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

### Automated items and CAT

A whole item becomes an automation CAT manages when it carries CAT's flag:

```js
flags: {
  cat: { automation: { source: "my-module", version: "1.2.0" } },
  // Cauldron of Plentiful Resources' form of the same, kept in step for worlds whose CAT reads it
  "chris-premades": { info: { source: "my-module", version: "1.2.0" } }
}
```

| What CAT does with it | From |
|---|---|
| Matches it to a character's item | the item's identifier, ruleset (`system.source.rules`) and type |
| Offers it in the medkit, and in Mass Apply | your compendium, registered as a source: `cat.api.registerAutomationModule("my-module", …)` on `catReady` |
| Offers an update | `version` in the compendium higher than on the character's item |
| Chooses between sources | each source's priority and on/off switch, in CAT's settings |

- An item without the flag is not an automation: CAT never offers it (demos, legacy copies).
- Raise `version` whenever the item changes. Midi QOL Content does it when its packs are compiled: an item that
  changed gets the module's version, then a count under it (14.20.0, 14.20.0.1).
- Midi QOL Content's sample items are registered this way under the source `midi-qol-content`.
- Overlays are not CAT automations. midi keeps CAT's Mass Apply from replacing an overlaid item
  ([Overlays and CAT's Mass Apply](#overlays-and-cats-mass-apply)).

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

**From recipes**: open the overlay in the item view and attach recipes to the item it makes
([Recipes on an overlay](#recipes-on-an-overlay)).

**By hand**: an overlay is an ordinary item with this flag, and whatever entries, effects and activities it adds.

```js
flags: { "midi-qol": { overlay: {
  identifier: "wall-of-fire",
  rules: "2024",
  version: "2",
  changes: [
    { key: "system.activities.dnd5eactivity000.regionBarrier.enabled", value: "true", type: "override" },
    { key: "system.activities.dnd5eactivity000.regionBarrier.sideDepth", value: "10", type: "override" }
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
| A module | mark the pack in the manifest (`flags: { "midi-qol": { overlays: true } }` on the pack), or call `MidiQOL.rules.registerOverlays(packId, moduleId)` |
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

## Recipes (with Midi QOL Editor)

A **recipe** is a ready-made piece of automation you attach to an item: rules, the activities and effects they need,
settings, and fields to set on the item. Attaching writes all of that into the item, so nothing extra runs in play
and the item works without the recipe being present. Recipes are for the item you are building, most often homebrew
(which no overlay can match, having no identifier), and for an overlay you are building
([Recipes on an overlay](#recipes-on-an-overlay)).

"Recipe" used to name the editor's one-rule starting points ("Add from a recipe"). Those are now **rule templates**.

### Attaching one

1. Open the item in the item view. The **Recipes** bar is under the header.
2. **Attach a recipe** lists the recipes in the library. One that can't apply is greyed and says what the item lacks.
3. Choosing one opens the review. Nothing is written until you press **Attach**.

Or **drag a recipe** from the compendium or the Items directory onto the item view: the review opens for it. Dropped on
an activity's or effect's block, a recipe that attaches to one is attached to that one.

| The review shows | What you do |
|---|---|
| What it needs | For each part the recipe needs (say, a save activity), pick one of the item's that fits, or **Add the recipe's own** when the recipe offers one |
| What it adds | Read its rules as sentences, and the activities and effects it brings |
| What it changes on the item | Untick any field change you don't want |
| Its settings | Set the recipe's own options |

Who may attach: whoever may edit the item's rules (a GM; an owner when the world lets players use the rules editor).

### After attaching

- The recipe's rules are marked with its name and are read-only. They name the parts you chose directly ("use On a
  miss on the target"), so they read as any rule of the item's does.
- Its options (a damage type, a formula, start or end of the turn) are in the item's settings, where you can change
  them. The parts it uses are not settings: change them with **Parts**.
- A recipe can be attached to one item more than once. Each attachment has its own settings and parts.

| Button | What it does |
|---|---|
| **Parts** (shown when the recipe uses parts of the item) | Reopens the choice of which activities or effects it uses. Its rules are written again naming the new ones. A part the recipe brought that you no longer choose is removed; one you still choose stays as it is. |
| **Update** (shown when the library has another version) | Replaces the recipe's rules and the parts it brought. Your settings and chosen parts are kept. A part it brought that you edited is kept as you left it. Anything new that needs an answer is asked. |
| **Detach** | Removes its rules, the parts it brought and its settings. Each field it set goes back to what it was, unless you changed that field since. A part you edited is kept unless you tick it. |
| **Make this mine** | Keeps everything and cuts the link: the rules become the item's own, editable, and are no longer updated. |

The list button on the bar opens **All items' recipes**: every item you can edit with a recipe attached, its version
against the library's, and one button to update the ticked ones.

### Recipes on an overlay

A recipe can be attached to an overlay too, so an overlay for a book's item can be put together from recipes. GM only,
as overlays are.

1. Open the overlay in the item view, shown as **the item it makes** (its base with the overlay applied).
2. The Recipes bar is there, and a dropped recipe is taken, as on any item. The review offers the base item's
   activities and effects as parts.
3. What the recipe writes goes to the overlay at once, as its difference from the base: its rules, the parts it
   brought, the fields it set. The overlay's version is raised, so items already overlaid follow.

| | On an item | On an overlay |
|---|---|---|
| Where the recipe's record is kept | the item | the overlay item; nothing of it is written to the characters' items |
| Its options | the item's settings | settings of every overlaid item. What you chose when attaching is their default; each item's owner can change theirs |
| Parts, Update, Detach, Make this mine | as above | the same, in the overlay's view; **All items' recipes** lists overlays too |

- Shown as the overlay alone or as its base, the bar is not offered: a recipe needs the whole item to choose parts from.
- An overlay with no base to show (none found for its identifier) takes recipes on itself, with only its own parts to
  choose from.
- A base item that has settings of its own keeps them: an overlay's settings are read only when the item has none,
  so a recipe's options on such an overlay don't reach the overlaid items. Use recipes without options there.

### The library

Recipes come from **sources**:

| Source | How it becomes one | Priority |
|---|---|---|
| The world's items | any item in the Items directory that is a recipe | 400 |
| A compendium you marked | right-click an Item compendium: **Holds midi recipes**, or add it in **Recipe sources** | 300 |
| A module's compendium | marked in its manifest: `flags: { "midi-qol": { recipes: true } }` on the pack (or `{ "priority": 100 }`) | 200, or what it declares |

**Recipe sources** (the layers button on the Recipes bar, GM only) lists every source with its recipe count:

- **On / off**: a source switched off offers no recipes.
- **Priority**: when two sources have a recipe with the same id, only the one from the source of higher priority is
  offered, and attached items update from it. So a copy of a shipped recipe in your world, kept under the same id,
  replaces the shipped one.
- **Add a compendium / No longer a source**: the same as the right-click mark.

Attach a recipe lists what is offered under each source and folder, as the compendium is laid out.

### The recipes Midi QOL Content ships

The **MidiQOL Recipes** compendium (priority 100): 45 recipes, taken from what the sample and SRD items do. Open it to browse: each recipe's description says what it does,
what it attaches to, what it needs, the parts you choose when attaching and its settings.

| Folder | Recipe | Attaches to | Parts you choose | Settings |
|---|---|---|---|---|
| Ending an effect | A check as an action ends it | an effect |  | The ability (default Strength); a skill, if any (default Athletics); the DC, a formula (default: the DC of what applied the effect) |
|  | A nearby creature can end it as an action | an effect |  |  |
|  | A save as an action ends it | an effect |  |  |
|  | A save each turn ends it | an effect |  | When the save is repeated: the end (default) or the start of its turn |
|  | A save when damaged ends it | an effect |  | Whether the save has advantage (default: yes) |
|  | Damage at the end of its turn, then it ends | an effect |  | The damage, a formula (default 2d4); its type (default acid) |
|  | Damage ends it | an effect |  | Whose damage ends it: anyone's (default), its caster's, or its caster's and the caster's side |
|  | Ends when the creature attacks or casts | an effect |  |  |
|  | Ends when the creature drops to 0 hit points | an effect |  |  |
|  | Three saves end it, three failures make it last | an effect |  |  |
| Each turn | An activity used on the creature each turn | an effect | The activity (or the recipe's own) | When: the start (default) or the end of its turn |
|  | Damage each turn | an effect |  | The damage, a formula (default 1d6); its type (default fire); the start (default) or the end of its turn |
|  | Healing or temporary hit points each turn | an effect |  | The amount, a formula (default 1d4); hit points or temporary hit points; the start (default) or the end of its turn |
| While an effect lasts | Attackers must save or choose another target | an effect |  | The save's ability (default Wisdom); the DC, a formula (default: the DC of what applied the effect) |
|  | Attacks against it have advantage or disadvantage | an effect |  | Disadvantage (default) or advantage |
|  | Can't benefit from being invisible | an effect |  |  |
|  | Can't regain hit points | an effect |  |  |
|  | Extra damage from its caster's hits | an effect |  | The damage, a formula (default 1d6); its type (default necrotic) |
|  | Its caster takes the same damage | an effect |  |  |
| When a save fails | A condition on a failed save | a save activity |  | Which conditions (default Prone) |
|  | Advantage or disadvantage on the save | a save activity |  | Advantage (default) or disadvantage; always, or only in combat (default) |
|  | Pushed away on a failed save | a save activity |  | How far, in feet (default 10); a formula is allowed |
| On a hit | A bonus to the owner's damage rolls | the item |  | The bonus, a formula (default 1d4); what it applies to |
|  | Extra damage against a kind of creature | the item |  | The kinds of creature (default dragons); the damage, a formula (default 3d6); its type (default: the item's own) |
|  | Extra damage the player may add on a hit | the item |  | The damage, a formula (default 1d8); its type (default: the attack's own); which attacks |
|  | Extra damage when the owner hits | the item |  | The damage, a formula (default 1d6); its type (default: the attack's own); which attacks; every hit (default) or once on each turn |
|  | Extra damage when this item hits | the item |  | The damage, a formula (default 1d6); its type (default: the attack's own) |
|  | On a hit, add an activity's damage (a smite) | the item | The activity | Melee weapon hits only (default) or any attack that hits |
|  | On a hit, offer one of the item's activities | the item | The activity |  |
| On a miss or a made save | A lesser effect on a successful save | a save activity | The effect |  |
|  | Damage on a miss | an attack activity | The activity used on a target that is missed (or the recipe's own) |  |
| When used | Ends conditions on the targets | the item |  | Which conditions (default Poisoned) |
| Damage taken | A creature with the effect takes less damage | an effect |  | The change to the damage, a formula (default -3; negative reduces); the damage types it applies to (default all) |
|  | The owner takes less damage | the item |  | The change to the damage, a formula (default -3; negative reduces); the damage types it applies to (default all) |
| Rolls | A bonus the player may add to a roll | an effect |  | The bonus, a formula (default 1d4); which rolls (default attack rolls, saving throws and ability checks); once a turn (default) or every roll |
|  | A bonus to its rolls | an effect |  | The bonus, a formula (default 1d4); which rolls (default all) |
|  | Advantage or disadvantage on its rolls | an effect |  | Advantage (default) or disadvantage; which rolls (default attack rolls) |
| Reactions | As a reaction, an ally rerolls a failed save | the item | The activity that is the reaction (or the recipe's own) |  |
|  | As a reaction, an attack on a creature next to you has disadvantage | the item | The activity that is the reaction (or the recipe's own) |  |
|  | As a reaction, reduce damage you take | the item | The activity that is the reaction (or the recipe's own) | The change to the damage, a formula (default -5; negative reduces) |
|  | As a reaction, reduce the damage a creature next to you takes | the item | The activity that is the reaction (or the recipe's own) | The change to the damage, a formula (default -(1d10 + @self.prof)) |
| Areas | An area that affects creatures entering it or ending their turn there | an activity | The activity used on a creature in the area | On entering, at the end of its turn there, or both (default) |
|  | Damage for moving through the area | an activity |  | The damage, a formula that may read @event.travelled, the feet moved (default 2d4 for each 5 feet); its type (default piercing) |
|  | When the area ends, an activity is used on those in it | the item | The activity |  |

A save repeated by these recipes is the save that applied the effect, at its DC, so they need no settings for it.

- **Reactions** use one of the item's activities as the reaction (the recipe can add one), so their uses and cost are
  that activity's. Their distances (5 feet, 60 feet) are fixed: use **Make this mine** to change one.
- **Areas** are for an activity that places an area that stays (its area settings on).
- **On a hit, add an activity's damage (a smite)** works as the SRD Divine Smite sample does: the activity's damage is
  added to the weapon's hit, on its card, and taking it pays for the activity (a spell slot chosen in the prompt, at
  whose level the damage scales). There is no second use or card, but a spell added this way counts as cast: reactions
  to a spell being cast can answer it, and it is the turn's spell slot. The added activity's own rules run with the
  hit, so a rule on it ("1d8 more against a Fiend or Undead") applies here as when the activity is used by itself.

### Making a recipe

There is no "save as recipe" yet: a recipe is made by hand. It is an ordinary item with this flag, its rules where an
item keeps them (on itself, its activities, its effects), the activities and effects it brings, and its settings.

```js
flags: { "midi-qol": {
  recipe: {
    id: "repeat-save-ends",        // its identity
    version: "3",                  // set by hand; raise it when the recipe changes
    attach: "item",                // "item", or "activity" / "effect": attached to one of the item's
    host: "!transfer",             // activity / effect: which ones it can attach to (a condition, as a setting's filter)
    itemTypes: ["spell", "feat"],  // optional
    changes: [{ key: "system.uses.max", value: "1" }]   // optional: fields set on the item
  },
  configSpec: [
    // A part the item must have: a "slot". With `bring` the recipe can supply its own activity or effect of that id
    { key: "save", label: "The save it repeats", type: "activity", filter: "type === 'save'", bring: "<an activity id of the recipe>" },
    { key: "times", label: "Times", type: "number", default: 1 }
  ]
} }
```

- In the recipe, rules name parts through settings (`"@config.save"`), never by id: that is what lets one recipe work on any item,
  and twice on one item. See [Rule Techniques](midi-next-Rule-Techniques), "A setting that names one of the item's parts".
- Attached to an activity or effect, the recipe item's own rules go to that host, which the recipe's rules name as
  `"@config.host"`.
- **On attaching, each part is written in.** Where a recipe's rule says `"@config.save"` (or `config.save` in a
  condition), the rule on the item names the part chosen. Only the recipe's other settings stay settings of the item.
- An activity or effect of the recipe that no slot brings is always added.
- On the item, a recipe's rule gets the id `<attachment id>.<rule id>` and reads the attachment's options.

## Known gaps

- A barrier's side and its direction have no fields in the editor yet; the overlay sets them.
- An overlay can't change part of a list.
- Stored formats may change during the alpha; overlays saved during the alpha may need saving again.
