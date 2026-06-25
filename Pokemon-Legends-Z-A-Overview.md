# Pokemon Legends Z-A Overview

Pokemon Legends Z-A support is a separate KM Editor game family. It uses its own project validation, cache, workflow services, data readers, and output planning so Z-A edits do not route through Sword and Shield or Scarlet and Violet behavior.

The first 2.0.0 Z-A release focuses on data editors and tools that can be handled safely through the current project model. Tera Raids and Hyperspace Bypass are not part of the Z-A surface.

## Project Flow

```mermaid
flowchart LR
    A["Choose Pokemon Legends Z-A"] --> B["Validate base RomFS and ExeFS"]
    B --> C["Validate output root"]
    C --> D["Build or reuse Z-A cache"]
    D --> E["Open Z-A editors"]
    E --> F["Save edits into Changes"]
    F --> G["Pick output mode and apply"]
```

Project Setup remembers Z-A paths separately from the other supported games. After changing games or changing paths, validate again before editing.

## Output Choices

Normal Z-A editors use the shared Changes page and offer the same Trinity output choices as Scarlet and Violet normal editors.

* Standalone writes LayeredFS output.
* Trinity Mod Manager writes files for Trinity Mod Manager packaging.
* Trinity Bypass writes output for the Trinity Bypass flow.

The output choice is made when applying pending changes. It does not change the clean base files.

## Supported Areas

Z-A support in 2.0.0 includes:

* Pokemon data.
* Trainers.
* Moves.
* Items.
* Placement.
* Wild Encounters.
* Static Encounters.
* Gift Pokemon.
* Trade Pokemon.
* Shops.
* Game Dump.
* Dump Importer.
* Mod Merger.
* Type Chart.
* Fashion Unlock.
* Z-A Data Cache.

See [[Pokemon Legends Z-A Editors And Tools]] for details on each editor and tool.

## Cache

Z-A has its own Trinity cache and its own cache size setting. The cache is not shared with Scarlet and Violet. See [[Pokemon Legends Z-A Data Cache]] for modes, size limits, warmup behavior, and clear cache behavior.

## Availability Rules

The Pokemon editor can show Pokemon records that exist in the data even when they are not available in Z-A. Other Z-A editors restrict species pickers to Pokemon marked as present in the Z-A Pokemon data so unsupported species are not offered for gifts, trades, encounters, trainer teams, or similar picks.

## Notes

Z-A support is new in 2.0.0. If an editor shows diagnostics, review the message before applying output. Most Z-A data workflows are normal Changes page workflows, so you can remove a pending edit before writing files.
