# Legends Z-A Game Dump

Game Dump exports supported Z-A project data as readable files for reference, comparison, or spreadsheet work. It is read only: it does not change the source project or Output Root.

## Quick Export

1. Validate the Z-A project whose effective data you want to inspect.
2. Open **Game Dump** and choose one or more categories.
3. Select the format offered for each category and choose an empty or dedicated destination.
4. Read the generated manifest before treating the export as complete.

For example, export Items as TSV plus JSON when you want a spreadsheet-friendly table and a structured copy of the same supported records. The Items output can then be used as a reference while preparing a price file for [[Dump Importer|Legends-Z-A-Dump-Importer]].

## Categories

* Pokemon
* Trainers
* Wild Encounters
* Gift Pokemon
* Trade Pokemon
* Moves
* Text
* Items
* Placement
* Shops
* Type Chart

Table categories can export TSV, CSV, JSON, or TSV plus JSON. Text can export TXT, JSON, or TXT plus JSON. Each selected category receives its own folder, and the dump includes a manifest describing the files and any diagnostics.

Use Game Dump to take a readable snapshot, compare data before and after an edit, or prepare item price data for [[Dump Importer|Legends-Z-A-Dump-Importer]]. An unavailable category remains blocked with a diagnostic instead of producing a result that looks complete.

## How A Dump Is Built

```mermaid
flowchart LR
    A["Validated Z-A project"] --> B["Category-specific reader"]
    B --> C["Supported records and labels"]
    C --> D["TSV, CSV, JSON, or TXT"]
    B --> E["Category diagnostics"]
    D --> F["Per-category folder"]
    E --> G["Dump manifest"]
    F --> G
```

Game Dump uses the same supported workflow view that the editor can resolve for the selected project. It does not copy every internal file or claim that an unsupported category was exported. The manifest is the technical index: it records which category files were produced and reports category-level problems alongside them.

## Read-Only Boundary

Export destinations are separate from the Output Root. A dump is reference data, not a loadable mod and not a reviewed change plan. Editing a generated CSV or JSON file does nothing to the project unless a supported importer explicitly accepts it and sends accepted rows through Changes.

See also: [[Z-A Overview|Legends-Z-A-Overview]], [[Dump Importer|Legends-Z-A-Dump-Importer]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
