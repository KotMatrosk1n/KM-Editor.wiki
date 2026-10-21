# Legends Arceus Text Editor

Text edits existing PLA messages while preserving their identities and control syntax. Select the language and message file before changing a row; interface language and game message language are separate settings.

## How To Use It

1. Validate a PLA project and open Text.
2. Select the message language, file, and existing row.
3. Start Editing, change the text, and Stage.
4. Review and Apply. Reopen the file to check its effective output.

The editor supports the existing English, French, German, Italian, Japanese kana and kanji, Korean, Spanish, Simplified Chinese, and Traditional Chinese message resources. Russian and Ukrainian interface choices do not create new game message banks.

## Message Resources

PLA stores paired `.dat` and `.tbl` resources under `bin/message/<language>/`. The table supplies message identities and the data file supplies content. Keep identifiers, control arguments, and placeholders intact unless the specific change calls for them.

Changing a displayed Pokemon name does not change its species ID. Pending Pokemon, move, type, and item name edits can appear in other editor labels and searches before Apply. Discarding that Text edit returns those labels to their effective source values. Sprite identity still uses the original identity rather than edited display text.

For example, rename a Pokemon in the selected language and then search Pokemon Data for that name. Its personal record still points to the same species and form, and another language's message remains unchanged.

## Boundaries

This is not a dialogue graph or quest editor. It does not add event branches, rewrite arbitrary scripts, or guarantee that replacing a name changes every authored story reference.

Staged Text composes with supported PLA edits. The reviewed plan checks both source content and output preimages; stale plans must be reviewed again. Missing generated output can be recreated from current valid sources without modifying Base files.

Related: [Language Settings](Language-Settings), [Pokemon Data](Legends-Arceus-Pokemon-Editor), and [Changes and Apply](Changes-and-Apply).
