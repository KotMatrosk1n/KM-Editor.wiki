# Scarlet And Violet Overview

Scarlet and Violet use a dedicated editor family in KM Editor. Select the matching game, connect clean base data, choose an Output Root, and validate the project before opening an editor. Normal editors stage changes for one shared review. Advanced executable editors review and apply inside their own pages.

Basic [Mod Merger](Mod-Merger) is available from Tools before project validation and does not require an original dump. Advanced uses matching original files, with compression support where required. The project setup requirements below apply to ordinary game data editing.

## Start Here

For normal data editors, provide:

* A clean Base RomFS with both `arc/data.trpfd` and `arc/data.trpfs`.
* A separate clean Base ExeFS. Project validation requires both base folders even when the selected data editor reads only RomFS records.
* The required external support folder selected by the user for Scarlet and Violet editor access.
* An Output Root where KM Editor can read existing loose output and write the next result.
* Scarlet or Violet selected as the game.
* A successful **Validate Paths** result.

Advanced executable editors additionally require that Base ExeFS contains a supported `main` build. Keep both base sources separate from generated output.

The normal editing path is:

```mermaid
flowchart LR
    A["Clean Base RomFS"] --> C["Resolve the current source row"]
    B["Newest supported loose file in Output Root"] --> C
    C --> D["Edit mapped fields"]
    D --> E["Stage in Changes"]
    E --> F["Review records and target files"]
    F --> G{"Choose output mode"}
    G --> H["Standalone"]
    G --> I["Trinity Mod Manager"]
    G --> J["Trinity Bypass"]
```

## Find The Right Editor

| Area | Workflows |
| --- | --- |
| Pokemon data | [Pokemon](Scarlet-and-Violet-Pokemon-Editor), [Moves](Scarlet-and-Violet-Moves-Editor), [Items](Scarlet-and-Violet-Items-Editor), [Trainers](Scarlet-and-Violet-Trainers-Editor), [[Text Viewer]] |
| Encounters | [Wild Encounters](Scarlet-and-Violet-Wild-Encounters-Editor), [Static Encounters](Scarlet-and-Violet-Static-Encounters-Editor), [Tera Raids](Scarlet-and-Violet-Tera-Raids-Editor), [[Gift Pokemon Editor]], [[Trade Pokemon Editor]] |
| World and economy | [Placement](Scarlet-and-Violet-Placement-Editor), [Shops](Scarlet-and-Violet-Shops-Editor) |
| Project tools | [[Settings]], [Mod Merger](Scarlet-and-Violet-Mod-Merger), [[Game Dump]], [[Dump Importer]] |
| Models and audio | [3D Model Editor](3D-Model-Editor) and [Sound Studio](Sound-Studio) under Tools |
| Team Star bosses and rosters | [Starmobiles Editor](Starmobiles-Editor) for boss stats and moves, and [Star Barrage](Starmobiles-Editor#star-barrage-rosters) for original and rematch pokemon |
| Advanced workflows | [Type Chart](Scarlet-and-Violet-Type-Chart), [Fashion Unlock](Scarlet-and-Violet-Fashion-Unlock), [Hyperspace Bypass](Hyperspace-Bypass), TM Machine Controls, Habitat Coordinates, [[Gameplay Settings]] |

## How Source Layers Work

Normal editors request a virtual RomFS path. KM Editor resolves that path from the current project instead of assuming the clean archive is always the active source:

1. A supported loose copy in the Output Root takes precedence.
2. If more than one supported output layout contains that path, the newest loose copy wins.
3. A loose copy in the Base RomFS is considered next.
4. Otherwise the file is read from the clean archive pair.

For example, if the Output Root already contains a modified `avalon/data/waza_array.bin`, the Moves Editor opens that layered file. A new edit therefore builds on the current mod instead of silently reverting the move table to its clean base value. The source and layer labels tell you which copy supplied the selected record.

The Scarlet and Violet cache accelerates clean archive access. It does not make Output Root files persistent cache inputs, so a newly applied loose file can become the active layer without an old cached output copy taking its place. See [[Settings]] for cache modes, limits, status, and cleanup.

## Summary Views And Tera Blast

[IV and EV Screen](Scarlet-and-Violet-IV-And-EV-Screen) adds a Beta Summary mode that cycles between calculated stats, raw IVs, numeric EVs, and the normal EV graph. Raw IVs do not include Hyper Training adjustments.

[Tera Blast](Scarlet-and-Violet-Tera-Blast) adds seven controls for its type and category rules, Stellar power and effectiveness, and two self stat drops. Ordinary move data and these executable settings can be staged together. Both features preserve supported native Gameplay Settings output; refresh and upgrade a separately installed package after changing the standalone project.

## TM Machine Controls And Habitat Coordinates

Both workflows require a verified Scarlet or Violet 4.0.0 source layout.

**TM Machine Controls** manages recipe availability and material visibility separately. Recipe availability can follow normal progression or make all 229 recipes available. **Always visible** shows material names in the recipe panel and tracking window while preserving quantity checks. If the editor reports an older tracking-only patch, reapply **Always visible** and review the output to cover both screens.

**Habitat Coordinates** searches Paldea, Kitakami, and Blueberry habitat rows by Pokemon, form, Pokedex number, or Pokedex map cell. The editor labels the selected Pokemon and source row and can stage a different map cell only when that cell already exists in the exact loaded region source. It does not create arbitrary coordinates, move an overworld encounter, or infer a new habitat cell from a visual map position.

Both workflows bind edits to the loaded source revision and require review before output. A missing DLC region remains unavailable without blocking supported regions.

In **Advanced Editors > Gameplay Settings**, enable the feature and apply it in Changes for Scarlet or Violet 4.0.0. The game’s Options menu then includes Level Cap, Experience Rate, Experience Share, and Wild Spawn Limit. The level cap covers normal battle experience, Rare Candy, and Exp. Candy. See the [Gameplay Settings guide](Gameplay-Settings#scarlet-and-violet-project-output) for output modes and saving your choices.

## Output Modes

The output mode changes the package layout, not the logical edit:

| App action | Written layout | Descriptor behavior | Use it when |
| --- | --- | --- | --- |
| **Output as Standalone** | Loose files below `romfs/...` | Writes a matching `romfs/arc/data.trpfd` | The Output Root should be self-contained |
| **Output for Trinity Mod Manager** | RomFS-relative files such as `world/data/...` | Does not write a descriptor patch | Another tool will package the RomFS-relative files |
| **Output for Trinity Bypass** | Loose files below `romfs/...` | Does not write a descriptor patch | A compatible bypass is already installed |

Normal edits use [[Changes and Apply]]. A single logical edit may require more than one file; item-based evolutions are one example. Always review the complete output plan, not only the first file listed.

Advanced executable editors are different. They offer only **Output as Standalone**, write `exefs/main`, and keep their own stage, review, apply, and uninstall controls. Supported executable edits share one generated `main` through feature ownership, so uninstalling one feature preserves the others.

## Safe Working Habits

* Keep untouched Base RomFS and Base ExeFS sources.
* Treat the Output Root as the current layered state, not as a disposable copy of the base.
* Read source and layer labels before changing a shared table.
* Revalidate after changing the game or any project path.
* Review pending records, diagnostics, and every target file before output.
* Use a clean Output Root to isolate a conflict.
* Use an advanced editor's uninstall action instead of replacing its generated `main` by hand.

For symptom-based recovery steps, see [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].

## Titan Battles And Partners

[Titan Swapper](Titan-Swapper) is a 4.0.0 Beta Editor with eleven edition appropriate phases. It keeps the original story actor and chooses a separate base form combat replacement. Complete encounter behavior remains pending game verification. Supported native Gameplay Options and TM material visibility changes compose through their verified script ownership.

The five Titan partner teams also synchronize supported lead identity edits with their scene actors and cannot enable Terastallization. Older eligible unchanged KM owned output can be repaired in the next reviewed editor operation, preserving current choices and external files. See [Trainers](Scarlet-and-Violet-Trainers-Editor) for partner ownership and [Editable YAML Game Dumps](Editable-YAML-Game-Dumps) for supported data imports.

## Blueberry Quests And Treats

[BBQ Rewards](BBQ-Rewards) sets individual or filtered BP rewards, and [Support Board](Support-Board) sets request prices. [Snacksworth](Snacksworth) controls each treat's solo and group eligibility separately for Scarlet and Violet, with supported dialogue updates. These editors use normal staged RomFS output and preserve player progression.
