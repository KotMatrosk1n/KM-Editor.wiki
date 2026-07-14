# Game Dump

Game Dump exports supported editor data to a separate folder for review, comparison, scripting, or spreadsheet work. This shared page covers Sword and Shield plus Scarlet and Violet. Legends Z-A uses [[Legends Z-A Game Dump]].

## Before You Start

Validate the project and choose a dedicated destination folder that does not overlap Base RomFS, Base ExeFS, or Output Root. Existing generated files may be replaced after confirmation.

## How To Use It

1. Open **Tools > Game Dump**.
2. Choose a destination folder. KM Editor remembers it separately for each game.
3. Search or filter the available categories, then select the categories and formats you need.
4. Inspect the selections above and confirm the selected category count in the numbered **Review** section.
5. Choose **Generate Dump Files**.

Formats can include TSV, CSV, JSON, or TXT depending on the category. Tabular formats are convenient for review; JSON keeps richer structure and provenance.

## Game Differences

Both shared workflows can export items, Pokemon, moves, text, trainers, gifts, trades, wild and static encounters, shops, placement, and the type chart when their sources are available. Sword and Shield also has rental, raid battle, raid reward, raid bonus reward, and behavior categories. Scarlet and Violet has a Tera Raid category instead.

## Output

Each category writes to its own folder, and a manifest records the selected game, requested category formats, generated relative paths and sizes, and diagnostics. Categories that cannot load remain unavailable with a reason instead of producing empty output.

Game Dump never stages game edits and never writes to the project's Output Root. Use [[Dump Importer]] or a normal editor when you want to turn supported external data back into staged changes.

## Common Problems Or Limits

- **A category is unavailable:** the selected game, project files, or workflow does not support it.
- **Old and new exports are mixed:** use a fresh destination or confirm replacement of matching generated files.
- **The dump differs from the editor:** run **Validate Paths** after changing Output Root, then export again.
- **An exported column cannot be imported:** export support is broader than import-profile support.

Related: [[Dump Importer]], [[Legends Z-A Game Dump]], [[Project Setup]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
