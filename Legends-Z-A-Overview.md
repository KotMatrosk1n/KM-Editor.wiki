# Legends Z-A Overview

Legends Z-A is an independent KM Editor game family with its own validation, cache, readers, editors, and output planning. Its editor state and output plans stay within Z-A workflow services.

## Start Here

1. Select Legends Z-A in Project Setup.
2. Choose separate **Base RomFS** and **Base ExeFS** directories.
3. Configure the optional **Pokemon Legends Z-A Support Folder** to enable normal data editors and archive backed tools.
4. Choose an existing Output Root before writing changes.
5. Select **Validate Paths**, open an editor, stage changes, then review them before applying.

The Output Root is layered over the clean base project. When more than one supported loose layout contains the same virtual file, KM Editor uses the newest copy. It then falls back to a supported output archive, loose base files, and finally base archive data. Changing the Output Root and validating paths reloads editor data from the new project without requiring a game switch.

## Editors

| Area | Pages |
| --- | --- |
| Pokemon data | [Pokemon](Legends-Z-A-Pokemon-Editor), [Trainers](Legends-Z-A-Trainers-Editor), [Moves](Legends-Z-A-Moves-Editor), [Items](Legends-Z-A-Items-Editor) |
| Encounters | [Wild](Legends-Z-A-Wild-Encounters-Editor), [Gift](Legends-Z-A-Gift-Pokemon-Editor), [Trade](Legends-Z-A-Trade-Pokemon-Editor) |
| World and economy | [Placement](Legends-Z-A-Placement-Editor), [Shops](Legends-Z-A-Shops-Editor), [[Text Viewer]] |
| Tools | [Game Dump](Legends-Z-A-Game-Dump), [Dump Importer](Legends-Z-A-Dump-Importer), [Mod Merger](Legends-Z-A-Mod-Merger), [[Settings]] |
| Advanced | [Ange Fight](Legends-Z-A-Ange-Fight), [Dex Layout](Legends-Z-A-Dex-Layout), [Type Chart](Legends-Z-A-Type-Chart) |

Pokemon Data shows all real personal rows, including Pokemon not marked present. It edits personal rows, Pokédex placement, evolutions, learnsets, compatibility, and verified Alpha Moves for existing species and form mappings. Species pickers in trainers and encounter editors show only Pokemon marked present, so availability is managed in one place.

Wild Encounters separates shared Pokemon record editing from placement and spawner settings. It supports held items, traits, levels, Alpha settings, IVs, and moves while keeping unknown structural conditions and drop data visible and read only.

Moves edits runtime battle and timing data with separate Normal Move, Plus Move, and Boss Move variants. Timing profiles remain isolated inside their owning variant, and bounded advanced controls plus complete selected-move restoration preserve every verified profile and occurrence. Items can restore a selected record from verified vanilla data, while physical TM move changes migrate Pokemon compatibility and synchronize the disc icon.

## Output Choices

Normal Z-A editors stage work in Changes and support three layouts:

* **Standalone** writes changed files under `romfs` and generates the matching descriptor.
* **Trinity Mod Manager** writes changed files as RomFS relative paths without a descriptor.
* **Trinity Bypass** writes changed files under `romfs` without a descriptor. Use it only when Trinity Bypass is already installed for the selected game.

Choose the layout expected by the tool that will load the output. Do not combine a descriptor from one layout with files from another.

Dex Layout stages work on its own page, then uses Changes for review and output. When a move or resize changes the Regular Dex boundary, the selected output mode changes RomFS packaging only and the required executable output still uses standard `exefs/main`.

Ange Fight, Type Chart, and Mod Merger use their own stage, review, and apply flows because they own different output rules. Ange Fight prepares Standalone data and descriptor output together.

## Safety Model

Editors preserve untouched data, validate mapped values before writing, and fail closed when a layout or required source cannot be proven safe. Existing rows are patched in place where possible. Documented growth operations rebuild the required structure while retaining untouched data. Read the diagnostics and Output Plan before applying.

See also: [[Project Setup]] · [[Editing Workflow]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
