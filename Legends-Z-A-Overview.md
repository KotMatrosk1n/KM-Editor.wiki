# Legends Z-A Overview

Legends Z-A support is a separate KM Editor game family. It has its own project validation, cache, workflow services, data readers, and output planning so Z-A edits do not route through Sword and Shield or Scarlet and Violet behavior.

The first 2.0.0 Z-A release focuses on data editors and tools that are present in the app now. Tera Raids, Text, and Hyperspace Bypass are not part of the Z-A workflow list.

## Project Flow

```mermaid
flowchart LR
    A["Choose Legends Z-A"] --> B["Validate base RomFS and ExeFS"]
    B --> C["Validate output root"]
    C --> D["Build or reuse Z-A cache"]
    D --> E["Open Z-A editors"]
    E --> F["Save edits into Changes"]
    F --> G["Choose output mode and apply"]
```

Project Setup remembers Z-A paths separately from the other supported games. After changing games or changing paths, validate again before editing.

## Supported Pages

### Editors

* [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]]
* [[Trainers Editor|Legends-Z-A-Trainers-Editor]]
* [[Moves Editor|Legends-Z-A-Moves-Editor]]
* [[Items Editor|Legends-Z-A-Items-Editor]]
* [[Placement Editor|Legends-Z-A-Placement-Editor]]

### Encounters And Pokemon Sources

* [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]]
* [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]]
* [[Gift Pokemon Editor|Legends-Z-A-Gift-Pokemon-Editor]]
* [[Trade Pokemon Editor|Legends-Z-A-Trade-Pokemon-Editor]]

### Economy

* [[Shops Editor|Legends-Z-A-Shops-Editor]]

### Tools

* [[Game Dump|Legends-Z-A-Game-Dump]]
* [[Dump Importer|Legends-Z-A-Dump-Importer]]
* [[Mod Merger|Legends-Z-A-Mod-Merger]]
* [[Data Cache|Legends-Z-A-Data-Cache]]

### Advanced Editors

* [[Type Chart|Legends-Z-A-Type-Chart]]

## Output Choices

Normal Z-A editors use the shared Changes page. When applying those pending changes, choose one of the Trinity output modes:

* Standalone writes LayeredFS output.
* Trinity Mod Manager writes RomFS relative files for Trinity Mod Manager packaging.
* Trinity Bypass writes Trinity Bypass compatible output for normal editor data.

## Availability Rules

The Pokemon editor can show Pokemon records that exist in the data even when they are not available in Z-A. Other Z-A editors restrict species pickers to Pokemon marked as present in Z-A Pokemon Data.

## Notes

Z-A support is new in 2.0.0. If an editor shows diagnostics, review the message before applying output. Most Z-A data workflows are normal Changes page workflows, so you can remove a pending edit before writing files.
