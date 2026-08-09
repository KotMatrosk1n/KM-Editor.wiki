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

## How Export Resolution Works

Game Dump uses the same effective project sources as the editors. A supported loose file in Output Root takes precedence over its clean base source, so the export describes the project you validated rather than an unrelated base-only snapshot.

```mermaid
flowchart LR
    A["Validated project layers"] --> B["Load selected categories"]
    B --> C{"Category available?"}
    C -->|"Yes"| D["Project records and source context"]
    C -->|"No"| E["Unavailable reason"]
    D --> F["Format as TSV, CSV, JSON, or TXT"]
    F --> G["Category folders plus manifest"]
```

Export is a projection, not a byte-for-byte backup. A TSV row can make a mapped field easy to compare while omitting internal structure that KM Editor preserves when editing the original format. Keep the original clean sources and Output Root even when you also keep a readable dump.

## Game Differences

Both shared workflows can export items, Pokemon, moves, text, trainers, gifts, trades, wild and static encounters, shops, placement, and the type chart when their sources are available. Sword and Shield also has rental, raid battle, raid reward, raid bonus reward, and behavior categories. Scarlet and Violet has a Tera Raid category instead.

## Output

Each category writes to its own folder, and a manifest records the selected game, requested category formats, generated relative paths and sizes, and diagnostics. Categories that cannot load remain unavailable with a reason instead of producing empty output.

A two-category export can look like this:

```text
dump folder/
  items/
    items.tsv
  pokemon/
    pokemon.json
  manifest.json
```

The exact filenames and available formats remain category-specific. Use the manifest as the inventory of that generation pass instead of assuming every selected category produces the same pair of files.

Game Dump never stages game edits and never writes to the project's Output Root. Use [[Dump Importer]] or a normal editor when you want to turn supported external data back into staged changes.

### Worked Example

Suppose you select Items as TSV and Pokemon as JSON. The result contains separate category output plus one manifest describing both requests. The Items table is convenient for sorting prices in a spreadsheet. The Pokemon JSON retains nested exported structure where that category supports it. Generating those files does not create an Items or Pokemon pending session.

If you later change an item price in the Output Root, validate that project and export Items again to capture the effective changed value. A stale earlier export remains an earlier observation; it does not update itself when the project changes.

## Common Problems Or Limits

- **A category is unavailable:** the selected game, project files, or workflow does not support it.
- **Old and new exports are mixed:** use a fresh destination or confirm replacement of matching generated files.
- **The dump differs from the editor:** run **Validate Paths** after changing Output Root, then export again.
- **An exported column cannot be imported:** export support is broader than import-profile support.

Related: [[Dump Importer]], [[Legends Z-A Game Dump]], [[Project Setup]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
