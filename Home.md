Welcome to the midi-qol wiki!

## Pages

- [Migrating to midi-qol 14.7: TokenDocuments and dnd5e 6.1](Token-Sets-Document-Mode), with what each module needs to change: [CAT](Token-Survey-CAT), [CPR](Token-Survey-CPR), [Gambit's Premades](Token-Survey-Gambits), [MISC](Token-Survey-MISC), [ddb-importer](Token-Survey-DDB-Importer) and [other modules](Token-Survey-Other-Modules)

## The fallback

Until 14.6.x a workflow's token sets (`workflow.targets`, `hitTargets`, `failedSaves`…) and midi's target hooks gave canvas **Tokens**. midi-qol is moving them to **TokenDocuments**. The **fallback** is midi still giving Tokens, as before. It is a hidden world setting, `tokenDocumentSets` (no entry in the settings menu):

| | Fallback **on** | Fallback **off** |
|---|---|---|
| Setting `tokenDocumentSets` | `false` | `true` |
| Token sets and target hooks give | canvas Tokens, as in 14.6.x | TokenDocuments |
| midi-qol 14.7.0 | the default | a GM or author can choose it |
| midi-qol 14.8.0 and later | removed | always |

To change it, run one of these as a GM, in a script macro or the browser console (F12). It applies to the whole world and reloads every client:

```js
await MidiQOL.setTokenDocumentSets(true);    // fallback off: TokenDocuments (what 14.8.0 does)
await MidiQOL.setTokenDocumentSets(false);   // fallback on: canvas Tokens (the 14.7.0 default)
MidiQOL.tokenDocumentSets();                 // which is it now? true = fallback off
```

Module and macro authors: turn the fallback off in a test world to see how your code behaves on 14.8.0.

See [Migrating to midi-qol 14.7](Token-Sets-Document-Mode) for the timeline (14.7.0, 14.8.0, 14.9.0), what each hook is given, and what to change.
