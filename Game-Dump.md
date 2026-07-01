# Game Dump

Game Dump exports supported editor data into files you can inspect outside KM Editor. It is useful when you want a readable pass over a project, a spreadsheet friendly view, or a set of JSON files for comparing data between versions.

Game Dump is available for Sword and Shield, Scarlet and Violet, and Legends Z-A. Each game family uses its own backend service, so export support can grow without making one game's rules bleed into the other.

## What It Does

```mermaid
flowchart LR
    A["Validated project"] --> B["Choose destination folder"]
    B --> C["Select categories"]
    C --> D["Choose file formats"]
    D --> E["Generate Dump Files"]
    E --> F["Category folders and manifest"]
```

The tool creates folders under the selected destination. If a matching folder or file already exists, KM Editor warns before writing so the overwrite is explicit.

## Formats

Available formats depend on the category.

| Format | Good for |
| --- | --- |
| TSV | Spreadsheet review and bulk editing |
| CSV | Spreadsheet apps that prefer comma separated files |
| JSON | Structured comparison, scripts, and lossless metadata |
| TXT | Text category output |

Some categories offer combined output such as TSV plus JSON. The tabular file is for quick review. The JSON file keeps richer structure and provenance.

## Common Categories

Game Dump follows the editor support for the selected game. Categories can include Pokemon, Moves, Items, Text, Trainers, Gift Pokemon, Trade Pokemon, Static Encounters, Rental Pokemon, Wild Encounters, Shops, Tera Raids, Raid data, Placement, Type Chart, and other supported editor data.

Scarlet and Violet plus Legends Z-A can export Text as `text.txt` and `text.json` when message data is available.

Unavailable categories stay visible with a reason when the loaded project does not contain the required data.

## Output Layout

Each selected category writes into its own folder. The output also includes a manifest so you can tell what was generated, which game was selected, which format was used, and where each file came from.

Example shape:

```text
dump folder
  items
    items.tsv
    items.json
  pokemon
    pokemon.tsv
    pokemon.json
  manifest.json
```

## Relationship To Editors

Game Dump does not stage edits and does not write to the LayeredFS output root. It reads the validated project data and writes export files to the destination folder you selected.

If you want to change game output, use an editor or [[Dump Importer]] where supported, then review through [[Changes and Apply]].

## When To Use This

* Sharing readable data snapshots.
* Comparing data before and after edits.
* Preparing spreadsheet passes.
* Keeping provenance close to exported data.

## Notes

Game Dump overwrites matching generated files in the destination after confirmation. Choose a dedicated dump folder if you want to keep old exports around.
