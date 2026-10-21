# Text Viewer

Text Viewer searches and edits supported message entries for Sword and Shield, Scarlet and Violet, and Legends Z-A. The screen is shared, but each game family uses its own message format.

Legends Arceus also uses the shared Text screen with a dedicated message adapter. See [Legends Arceus Text Editor](Legends-Arceus-Text-Editor) for its languages, source pairs, and limits.

## Before You Start

Validate the intended project first. Sword and Shield and Scarlet and Violet use the current interface language as their requested game-text language and can fall back to English when that folder is unavailable. Z-A Text has its own game-text language selector, so you can browse or edit one of its 11 languages without changing KM Editor's interface.

## How To Use It

1. Open **Editors > Text**.
2. In Z-A, choose the game-text language and source category you want to inspect.
3. Search by visible text, key, file, or context.
4. Select an entry and confirm its source file and line index.
5. Edit an enabled value, then stage it.
6. Review the staged text in [[Changes and Apply]].

Supported control tokens can be inserted with the editor's token controls. Line breaks appear as real lines in the selected editor and as a return marker in the one-line results table, while the staged value keeps the game's canonical control. Text Viewer edits the actual selected message entry; it does not machine-translate project text.

The toolbar inserts `\c` and `\r` as standalone controls. Add `\n` separately only when the message should continue on a new line, producing `\c\n` or `\r\n` by deliberate composition.

## Example

After raising a move's power, search for the matching description in the intended language, confirm the file and line index, and update the number in that entry. The move data and message entry remain two separately reviewed changes.

## Technical Model

```mermaid
flowchart LR
    A["Selected game family"] --> B["Matching message format and encoding"]
    C["Interface language"] --> D["Sword/Shield or S/V request"]
    E["Z-A Text language selector"] --> F["Z-A request"]
    D --> G["Resolved language or English fallback"]
    F --> G
    B --> H["Selected file and zero-based line index"]
    G --> H
    H --> I["Changed message entry only"]
```

Control tokens are structured parts of a message, not ordinary visible characters. Use the token controls so the writer can preserve the selected game's expected encoding.

### Message Controls

| Syntax | User meaning | Stored behavior |
| --- | --- | --- |
| `\n` | Line break | Starts a new line in the same message box. |
| `\t` | Tab spacing | Preserves horizontal alignment or spacing. |
| `\c` | Continue + clear | Waits for confirmation, clears the message box, and continues. |
| `\r` | Continue + scroll | Waits for confirmation, scrolls the message box, and continues. |
| `[WAIT n]` | Timed pause | Pauses for the stored numeric duration; do not assume a time unit from the raw value alone. |
| `[~ n]` | Indexed empty line | Represents an intentionally empty line. In Z-A, `n` is that source file's zero-based line index. |
| <code>{base&#124;reading}</code> | Pronunciation guide | Displays ruby or furigana above base text. A third part can preserve an alternate base copy. |
| `[VAR code(arguments)]` | Runtime text variable | Inserts game-supplied text. Keep an unverified hexadecimal code and its arguments intact. |

Use `\\`, `\[`, and `\{` for literal backslash, opening bracket, and opening brace characters. Inside a pronunciation guide, `\|` and `\}` escape literal delimiters.

Controls end at their documented boundary. For example, `First\ndownstairs` is `First`, a `\n` line break, and the ordinary word `downstairs`; `\nd` is not a separate control.

### Z-A Source Coverage

Z-A exposes all 427 editable DAT message tables in each of 11 game-text languages: English, Spanish, French, German, Italian, Japanese Kana, Japanese Kanji, Korean, Latin American Spanish, Simplified Chinese, and Traditional Chinese. The verified English inventory contains 76,810 editable lines. Search and filtering cover the complete selected-language inventory; Previous and Next move through bounded 500-row result pages.

The 12 source categories are Main Story, Side Missions, Mega Dimension, Battles and Z-A Royale, Items, Pokemon and Pokedex, Moves and Abilities, Trainers and Characters, Locations, Facilities and Services, UI and Shared Text, and Other Scripts. **All** selects every source. These categories describe mutually exclusive source-file ownership, not guesses about each line's subject, so mixed dialogue is not split into speculative Gym or Rival categories.

DAT owns the editable value. Its paired TBL supplies the read-only message key and terminal sentinel. Source path plus zero-based line index is the stable edit identity; a message key remains searchable metadata and can be absent, opaque, or duplicated without changing which line is written.

## Output And Safety

Only changed entries are staged. Non-ASCII project paths and message text are supported without changing unrelated entries.

## Common Problems Or Limits

- **The expected Sword/Shield or S/V language is missing:** confirm the selected interface language and that the project contains the matching game message folder. English may be used as the fallback.
- **The expected Z-A language is missing:** choose it in Text's own language control and inspect the resolved language diagnostic. The interface language does not limit the Z-A choices.
- **An entry is read only:** its file or encoding is not currently writable.
- **Search results look stale after changing Output Root:** run **Validate Paths** to reload the project.
- **Text changed but behavior did not:** dialogue and gameplay data are separate.

Related: [[Settings]], [[Project Setup]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]], [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
