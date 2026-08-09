# Text Viewer

Text Viewer searches and edits supported message entries for Sword and Shield, Scarlet and Violet, and Legends Z-A. The visible surface is shared, while each game family keeps its own text format and writer.

## Before You Start

Choose the intended interface language in Settings, then validate the project. Workflows that use game text request the matching game message folder when that language is available and fall back to English when it is not. Changing the interface language reloads text-backed workflows; it does not create a project edit by itself.

## How To Use It

1. Open **Editors > Text**.
2. Search by visible text, key, file, or context.
3. Select an entry and confirm its source file and line index.
4. Edit an enabled value, then stage it.
5. Review the staged text in [[Changes and Apply]].

Supported control tokens can be inserted with the editor's token controls. Text Viewer edits the actual selected message entry; it does not machine-translate project text.

## Example

After raising a move's power, search for the matching description in the intended language, confirm the file and line index, and update the number in that entry. The move data and message entry remain two separately reviewed changes.

## Technical Model

```mermaid
flowchart LR
    A["Selected game family"] --> B["Matching message reader and writer"]
    C["Interface language"] --> D["Requested message folder"]
    D --> E["English fallback when needed"]
    B --> F["Selected file and line index"]
    E --> F
    F --> G["Changed message entry only"]
```

Control tokens are structured parts of a message, not ordinary visible characters. Use the token controls so the writer can preserve the selected game's expected encoding.

## Output And Safety

Only changed entries are staged. KM Editor keeps game-family text writers separate and uses strict Unicode bridge transport so non-ASCII project paths and text do not corrupt pending changes.

## Common Problems Or Limits

- **The expected language is missing:** confirm the selected interface language and that the project contains the matching game message folder. English may be used as the fallback.
- **An entry is read only:** its file or encoding is not currently writable.
- **Search results look stale after changing Output Root:** run **Validate Paths** to reload the project.
- **Text changed but behavior did not:** dialogue and gameplay data are separate.

Related: [[Settings]], [[Project Setup]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]], [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
