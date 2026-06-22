# Language Settings

Language Settings control KM Editor interface text. They do not translate game data, mod data, file names, paths, hashes, or edit payload values. That boundary matters because a translated UI should not quietly rewrite the thing you are trying to edit.

## Supported Languages

| Language | Status |
| --- | --- |
| English | Included |
| Spanish | Included |

More languages can be added later without changing the save or output format.

## Where To Change It

Open Settings and choose the app language. The selected language applies to shared app text, workflow navigation, Settings, diagnostics chrome, buttons, status pills, tooltips, Game Dump, Dump Importer, and supported editor labels.

```mermaid
flowchart LR
    A["Open Settings"] --> B["Choose language"]
    B --> C["App UI updates"]
    C --> D["Game data stays unchanged"]
```

## What Gets Translated

* App shell labels.
* Settings and project setup labels.
* Workflow names and descriptions.
* Common editor buttons.
* Diagnostics panel chrome.
* Output Plan and Save Result panels.
* Tooltips owned by KM Editor.
* Type Chart labels and actions.
* Game Dump and Dump Importer interface text.

## What Stays Raw

* Pokemon names.
* Move names.
* Item names.
* Trainer names.
* Message text from the game.
* File paths.
* Archive member paths.
* Record IDs.
* Field keys.
* Build IDs.
* Hashes.
* Pending edit payload values.

If the game says a thing, KM Editor tries to leave that thing alone. If KM Editor says a thing, the language setting can translate it.

## Good For

* Working in Spanish without changing mod data.
* Keeping diagnostics and tool controls readable.
* Checking translated labels while still seeing raw game names and IDs.

## Notes

Some highly specific backend diagnostics can still appear in English when they contain raw file or validation details. That is intentional until the diagnostic can be translated without hiding useful troubleshooting data.
