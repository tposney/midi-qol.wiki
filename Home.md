# midi-qol

midi-qol automates attacks, damage, saving throws and effects for the D&D 5e system in Foundry VTT. This wiki holds the migration guides; the reference documents live in the repository and are linked below.

## Which version

| midi-qol | Foundry | dnd5e | Branch |
|---|---|---|---|
| 14.7.x | 14 | 6.1 | `dnd5e-6.1` |
| 14.6.x | 14 | 6.0 | `dnd6` |
| 14.0.x | 14 | 5.3 | `v14` |
| 13.0.x | 13 | 5.2.4 to 5.3 | `v13` |

14.7.0 was released on 2026-11-18 and needs dnd5e 6.1 and DAE 14.6.10. 14.6.14 is the last 14.6 release: from 14.7.0 midi-qol is for dnd5e 6.1 or later. Foundry's update check offers 14.7.0 to a dnd5e 6.0 world, with a warning that it needs dnd5e 6.1; to stay on dnd5e 6.0, install 14.6.14 from its own manifest: `https://github.com/tposney/midi-qol/releases/download/v14.6.14/module.json`

## midi-next (14.20, coming)

The next generation of midi-qol, for dnd5e 6.1: much automation that needed a macro can become **rules**, data on
actors, activities, items, effects and world objects. Setting it up: [Getting Started](https://github.com/tposney/midi-qol/blob/midi-next/Getting%20Started.md) and the [README](https://github.com/tposney/midi-qol/blob/midi-next/README.md) (every setting, by the new settings window's tabs). **[Start here](midi-next)**, or go straight to
[Rules, with worked examples](midi-next-Rules) and [Rule techniques](midi-next-Rule-Techniques), or the [API reference](https://github.com/tposney/midi-qol/blob/midi-next/docs/api/README.md).

## Documents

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

## Migrating to 14.7 (macro writers and module authors)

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
