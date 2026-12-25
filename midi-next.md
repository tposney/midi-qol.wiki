# midi-next (midi-qol 14.20): start here

midi-next is the next generation of midi-qol, for Foundry 14 and dnd5e 6.1, to be released as 14.20.0. It is an **alpha** test,
not a beta: it runs and has been tested, but it is not finished. Features and stored formats may still change, so
back up a world before trying it.

**This page is the place to start.** Everything about midi-next is linked from here, in the order to read it.

## The biggest change: rules

Much of what needed a macro can now be a **rule**: a few lines of data on an item, activity, effect, actor or world object
that say *when* something happens, *whose* event it is, *whether* it applies and *what* midi does. midi runs it
itself. Hex, Sanctuary, Lucky, Spirit Guardians, Sentinel, metamagic and regeneration are each a rule or two, and you
can read every sample item's automation. The editor shows rules as sentences ("When the bearer is hit, if the attacker
applied this, deal 1d6 necrotic damage to the target") to read, and edits them as an outline of their keys (JSON for
what no input can show). Many combinations of a rule's parts have been tested, but not all of them: bugs may well
exist in combinations not tried yet.

→ **[Rules: what they can do, with worked examples](midi-next-Rules)**

## Companion modules

midi-next keeps to the engine; separate modules add the rest. The two most worlds want: **Midi QOL Content** (sample
items and overlays) and, for anyone writing automation, **Midi QOL Editor**, which replaces per-sheet editing with
one window for the whole item. Midi QOL Content also has an SRD Items compendium: SRD spells up to 3rd level,
many automated with rules only, a proof of concept to look at. Also: Midi QOL World (world generic actions and objects), Midi
QOL DAS HUD (a turn HUD), Roll Statistics, Encounter Chronicle (combat recaps), Readied Actions and the Setup Wizard. What each supplies: **[Companion modules](midi-next-Companion-Modules)**.

## Where to go next

| You are | Read, in order |
|---|---|
| **A GM or player** | [Getting Started](https://github.com/tposney/midi-qol/blob/midi-next/Getting%20Started.md) (install, the Overview's profiles, a tour of each settings tab, player settings) → [What's new](Home#whats-new-in-midi-next-1420) → [Settings](https://github.com/tposney/midi-qol/blob/midi-next/docs/Settings-2026-12-08.md) (the reorganised settings window, profiles) → [Rules](midi-next-Rules) (sections 1–3) → [Authoring and overlays](midi-next-Authoring-and-Overlays) |
| **Writing items or automations** | [Companion modules](midi-next-Companion-Modules) (install Midi QOL Editor) → [Rules](midi-next-Rules) → [Authoring and overlays](midi-next-Authoring-and-Overlays) → [Item specification](midi-next-Item-Specification) |
| **Bringing macros across** | [Rules](midi-next-Rules) → [From on-use macros to rules][onuse] → [Which mechanism to use][which] → [Deprecations][deprecations] |
| **Writing a module** | [Which mechanism to use][which] → [Architecture](midi-next-Architecture) → [Extending midi](midi-next-Extending) → [Facts and points][facts] → [API reference][api] |

## All pages

| Page | For | What it covers |
|---|---|---|
| [What's new](Home#whats-new-in-midi-next-1420) | everyone | What a GM and players see that 14.7 doesn't do |
| [Rules](midi-next-Rules) | everyone who automates | Where rules live (actors, activities, items, effects, objects, overlays), their parts, worked examples, events, actions, conditions, offers |
| [Action reference](midi-next-Action-Reference) | everyone who automates | Every key of a rule and every action (midi's and Midi QOL World's): parameters, defaults, where each can act, `then` / `else` |
| [Rule techniques](midi-next-Rule-Techniques) | everyone who automates | Small solutions that recur (smites, strikes, attack limits, drops, role effects...), many from an item in Midi QOL Content |
| [Authoring and overlays](midi-next-Authoring-and-Overlays) | content authors, GMs | The two ways to automate an item: a whole automated item (built in the editor, with recipes, shipped through CAT) and overlays that automate existing items in place |
| [Item specification](midi-next-Item-Specification) | content authors | Rules, sentences and the other parts of an item that are now data |
| [Architecture](midi-next-Architecture) | module and macro authors | How the parts fit, with diagrams: the workflow (flows, steps, step changes, the engine, points, the card) against 14.x's state machine; services, points, facts, rules, requests, the turn, companion modules |
| [Extending midi](midi-next-Extending) | module authors | What can be plugged in, wrapped or replaced, and how |
| [Companion modules](midi-next-Companion-Modules) | everyone | Midi QOL Editor, Content, World, DAS HUD, Roll Statistics, Encounter Chronicle, Readied Actions, Setup Wizard: what each supplies |

In the repository (branch `midi-next`):

| Document | What it covers |
|---|---|
| [From on-use macros to rules][onuse] | The on-use macro table's replacement, each old form and its rule, what is not the same |
| [Which mechanism to use][which] | Hooks, steps, services, rules, macros: which to reach for |
| [Getting Started](https://github.com/tposney/midi-qol/blob/midi-next/Getting%20Started.md) | A first setup: the modules, the Overview (front page) and its profiles, each settings tab in setup order with screenshots, player settings, the TroubleShooter, where automations come from |
| [Settings](https://github.com/tposney/midi-qol/blob/midi-next/docs/Settings-2026-12-08.md) | The Table settings window's tabs, the Overview's profiles, Player settings, where each 14.7 tab went |
| [Rule recipes](https://github.com/tposney/midi-qol/blob/midi-next/docs/RuleRecipes-2026-12-10.md) | Short notes on how existing rule actions and events do common item needs, each naming its item |
| [Facts and points][facts] | Reacting to what midi does from module code, in place of hooks, with worked examples |
| [Deprecations][deprecations] | What is going and in which release (14.21, 14.22, 14.24) |
| [README](https://github.com/tposney/midi-qol/blob/midi-next/README.md) | Installing and the companion modules; the Configuration Reference: every setting by tab with screenshots, the Overview, player settings; features, optional rules, troubleshooting |
| [Macros](https://github.com/tposney/midi-qol/blob/midi-next/MACROS.md), [Flags](https://github.com/tposney/midi-qol/blob/midi-next/FLAGS.md) | Macro API, effect flags |
| [API reference][api] | Every public function, hook, fact, point, service, rule event and rule action |

[onuse]: https://github.com/tposney/midi-qol/blob/midi-next/docs/OnUseToRules-2026-12-04.md
[which]: https://github.com/tposney/midi-qol/blob/midi-next/docs/WhichMechanism-2026-11-20.md
[facts]: https://github.com/tposney/midi-qol/blob/midi-next/docs/FactsAndPoints-2026-12-03.md
[deprecations]: https://github.com/tposney/midi-qol/blob/midi-next/docs/Deprecations-2026-12-03.md
[api]: https://github.com/tposney/midi-qol/blob/midi-next/docs/api/README.md

## API reference

Generated from midi-next's source and its doc comments: [the API reference][api], with pages for
[functions](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/functions.md), [hooks](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/hooks.md), [facts](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/facts.md),
[points](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/points.md), [services](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/services.md), [rule events](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-events.md),
[rule actions](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/rule-actions.md), [tags](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/tags.md) and [deprecated members](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/deprecated.md).

## What midi-next is for

1. **Items automated with less code.** Much of what needed a macro can be a rule, written in an editor that reads like
   rules text.
2. **A turn that midi understands.** midi knows what a creature has spent, what it can still do and what is waiting
   on whom, and shows it.
3. **An open module.** Every mechanic midi decides can be replaced, extended or switched off by another module
   without patching midi.

The aim is that a world on midi-qol 14.7 keeps working: settings, effect flags, onUse macros, hooks and API are
kept, with deprecation warnings where something is on its way out ([Deprecations][deprecations]). That is the
intention, not a guarantee: many interactions with other modules and worlds have not been tested, so back up first.

## Requirements

| | |
|---|---|
| Foundry | 14.369 or later |
| dnd5e | 6.1.x |
| DAE | 14.6.12 or later (the dnd5e 6 line) |
| Also required | socketlib, libWrapper |
| Recommended | [Midi QOL Content](https://github.com/tposney/midi-qol-content) (sample items, overlays, sample effects); [Midi QOL Editor](https://github.com/tposney/midi-qol-editor) for authoring (the whole-item view). Others: [companion modules](midi-next-Companion-Modules) |

## Installing

**Not released yet.** The first release, 14.20.0, will be published on its own update channel, `latest-next-beta` (the channel's
name; the release itself is an alpha).
It is never offered as an update to a 14.7 world, and is not listed on foundryvtt.com. Once it is out, install by
manifest:

```
https://github.com/tposney/midi-qol/releases/download/latest-next-beta/module.json
```

Until then the source is on the [`midi-next` branch](https://github.com/tposney/midi-qol/tree/midi-next). To go back
after trying it, install the 14.7 line again by its manifest. Stored formats are not frozen, so restore the backup
taken before trying midi-next rather than carrying a world back by hand.

## Status and limits

- **Formats may change.** Rules, plans, overlays and the new settings can change shape during the alpha; migrations
  begin once they are fixed.
- **Several features are off by default** or chosen per player: the hub (Foundry's hotbar is the default), click to
  attack, reminders, the "around me" view. The movement budget is shown but not enforced by default.
- **English only for the new text.** The editor's and the sentences' strings are not translated yet.
- **Lightly tested at the table.** Built and covered by automated tests, but hardly used in play yet.
- **Other modules are meant to work as with 14.7** until they use the new services; most have not been tried with
  midi-next. Adapters for Coven's Automation Toolkit exist on midi's side and are still to be reviewed with its
  author.

## Reporting

Issues: <https://github.com/tposney/midi-qol/issues>, saying "midi-next" and the build. The TroubleShooter's export
includes the providers and step changes in use, and what automates each item.
