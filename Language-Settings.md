# Language Settings

Language Settings control KM Editor interface text. This is the app localization system. It changes the labels, buttons, headings, status text, and tooltips that KM Editor owns.

It does not translate game data, mod data, file names, paths, hashes, or edit payload values. That boundary matters because a translated UI should not quietly rewrite the thing you are trying to edit.

## Supported Languages

| Language | Status |
| --- | --- |
| English | Included and used as the fallback language |
| Spanish | Included |
| French | Included |
| German | Included |
| Russian | Included |
| Ukrainian | Included |

More languages can be added later without changing the save or output format.

## Current Coverage

The current localization pass covers the shared desktop shell and the shipped editor surfaces for both Sword and Shield plus Scarlet and Violet. That includes:

* Main navigation.
* Project Setup.
* Workflows.
* Settings.
* Changes and Apply.
* Diagnostics chrome.
* Shared output panels.
* Common editor controls.
* Common buttons and status pills.
* KM Editor owned tooltips.
* Game Dump.
* Dump Importer.
* Type Chart labels and actions.
* Scarlet and Violet Data Cache controls.

Some highly specific backend diagnostics can still appear in English when they contain raw file or validation details. Those details stay raw so troubleshooting information remains precise.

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

## Why Game Text Stays Raw

Game data is editable data, not interface chrome. Pokemon names, move names, item names, trainer names, message text, file paths, and archive member paths are shown as the project provides them. That keeps English, Spanish, and future app languages from changing what gets written to LayeredFS output.

## When To Use This

* Working in any shipped interface language without changing mod data.
* Keeping diagnostics and tool controls readable.
* Checking translated labels while still seeing raw game names and IDs.

## Notes

English is the fallback language. If a future translation is missing a KM Editor owned phrase, the app can fall back to English instead of hiding the control or replacing data with a guessed translation.
