# KM Editor

KM Editor is a Windows editor for Pokemon Sword, Pokemon Shield, Pokemon Scarlet, Pokemon Violet, Pokemon Legends Z-A, and Pokemon Legends Arceus mod projects. It turns game records into searchable editors, keeps each game family isolated, and lets you review a complete output plan before anything is written.

Provide clean game files, choose a separate output folder, make your edits, and inspect the Changes page. The base dump stays unchanged.

Basic [Mod Merger](Mod-Merger) is available from Tools before project validation and does not require an original dump. Advanced uses matching original files, with compression support where required. The project setup requirements below apply to ordinary game data editing.

## Start With Your Game

| Game family | Start here | Troubleshooting |
| --- | --- | --- |
| Sword and Shield | [Sword and Shield Overview](Sword-and-Shield-Overview) | [Sword and Shield Troubleshooting](Sword-and-Shield-Troubleshooting) |
| Scarlet and Violet | [Scarlet and Violet Overview](Scarlet-and-Violet-Overview) | [Scarlet and Violet Troubleshooting](Scarlet-and-Violet-Troubleshooting) |
| Legends Z-A | [Legends Z-A Overview](Legends-Z-A-Overview) | [Legends Z-A Troubleshooting](Legends-Z-A-Troubleshooting) |
| Legends Arceus | [Legends Arceus Overview](Legends-Arceus-Overview) | [Legends Arceus Troubleshooting](Legends-Arceus-Troubleshooting) |

Each overview explains the files that game needs, the editor groups it supports, its output choices, and the advanced features that deserve extra attention.

Legends Arceus supports its dedicated 1.1.1 editors and standalone output. Mod Merger, Game Dump, and YAML import remain available only for their existing game families, not PLA.

Editor pages are written in layers. The opening and **How To Use It** sections are enough for a first edit. Keep reading for field ownership, source files, stored-value rules, worked examples, and the limits that make an edit safe.

[[Workbench]] is the shared project hub for recents, pins, bookmarks, saved views, notes, and output profiles. [Record Search And Inspector](Record-Search-And-Inspector) provides supported lookup, references, and record context. Analysis Tools were removed in 2.6.8; normal editors, game data caches, and output safety remain available.

## The Normal Workflow

```mermaid
flowchart LR
    A["Choose a game"] --> B["Select clean base files"]
    B --> C["Select an output root"]
    C --> D["Validate Paths"]
    D --> E["Start Editing and stage changes"]
    E --> F["Review staged changes"]
    F --> G["Inspect output plan"]
    G --> H["Write mod output"]
```

1. Choose the exact game in the [[Welcome Hub]], then open it.
2. Set clean Base RomFS and Base ExeFS folders in [[Project Setup]]. Both are required for a validated project, even when the editor you plan to use reads only RomFS data.
3. Set a separate Output Root for generated mod files.
4. Press **Validate Paths**. Editors remain locked if the project does not match the selected game.
5. Open **Workflows**, search for the editor you need, choose **Start Editing**, make a change, and stage it in the current session.
6. Open [[Changes and Apply]], choose **Review**, inspect the target files, and choose the output action offered for that game.

Staged work can move to Changes without being discarded. Unstaged drafts remain separate and must be staged, kept, or deliberately discarded when navigation requires it. Trainer and party drafts can span several trainers before one **Stage Trainer Changes** action submits them together. See [[Editing Workflow]] for the draft and session boundaries.

Most editors use this shared workflow. Some advanced editors keep staging, validation, and output inside their own page because their patch must be handled as one unit. The page will make that clear.

## How Data Moves Through KM Editor

KM Editor treats a project as layers, not as one folder to rewrite. For each supported source, an existing Output Root copy takes precedence over the clean base copy. Your draft then becomes a reviewed change on top of that effective source.

```mermaid
flowchart LR
    A["Clean base source"] --> C{"Output copy exists?"}
    B["Existing Output Root"] --> C
    C -->|"Yes"| D["Load output-layer record"]
    C -->|"No"| E["Load base record"]
    D --> F["Edit and stage"]
    E --> F
    F --> G["Review exact targets"]
    G --> H["Write owned output"]
```

For example, suppose a Pokemon record already has a custom stat in the Output Root. KM Editor loads that custom row, not the clean row underneath it. Changing one ability stages a difference against the custom row, and the output writer preserves the stat while updating the owned ability field. The source label and output plan let you verify that chain before writing.

## Sword And Shield Battle Tools

Use [Trainer Whiteout](Trainer-Whiteout) for defeat handling, [Trainer Dynamax](Trainer-Dynamax) for independent player and opponent permissions, and [Raid Dens](Raid-Dens) for den interaction. Whiteout and Dynamax require Beta Editors to be enabled after path validation.

## Find The Right Tool

| You want to change | Look under |
| --- | --- |
| Species stats, forms, evolutions, moves, items, or trainers | Core Editors |
| Wild, static, gift, trade, rental, or raid Pokemon | Encounters And Pokemon Sources |
| Shops, raid rewards, or starting inventory | Economy or Advanced Editors |
| Supported spawner or object transforms, Pokemon positions, or item pickups | Placement |
| Edit meshes, rigging, materials, animation clips, and game events | [3D Model Editor](3D-Model-Editor) under Tools |
| Browse and listen to game recordings | [Sound Studio](Sound-Studio) under Tools |
| Edit Team Star boss stats, types, abilities, and ordinary moves | [Starmobiles Editor](Starmobiles-Editor) under Scarlet and Violet Editors |
| Edit the pokemon in Team Star's original Star Barrages and rematches | [Star Barrage](Starmobiles-Editor#star-barrage-rosters) under Starmobiles |
| Set in-game experience, level caps, or Scarlet and Violet wild spawn limits | [[Gameplay Settings]] |
| Other executable behavior such as frame rate, limits, or special mechanics | Advanced Editors and [[ExeFS Patches]] |
| Let players choose Gym Leaders or change Wild Area weather | [Dynamic Gym Leaders](Dynamic-Gym-Leaders) and [Weatherman](Weatherman) |
| Set claim limits or update an existing Sword or Shield gift mod | [Royal Gift and Mystery Gift](Royal-Gift-and-Mystery-Gift) |
| Plan a Max Lair route or edit Battle Cafe rewards | [[Dynamax Adventures]] and [Sword and Shield Overview](Sword-and-Shield-Overview) |
| Control S/V TM availability or edit verified Pokedex habitat map cells | [Scarlet and Violet Overview](Scarlet-and-Violet-Overview) |
| Swap Z-A trainer pool members or edit trainer identity and fashion data | [Legends Z-A Overview](Legends-Z-A-Overview) and [Legends Z-A Trainers Editor](Legends-Z-A-Trainers-Editor) |
| Edit the opening cinematic lettering in Legends Z-A | [Title Card](Legends-Z-A-Title-Card) |
| Set local rewards, story requirements, and event access in Legends Z-A | [Mystery Gift](Legends-Z-A-Mystery-Gift) |
| Replace the guards at Lysandre Labs in Legends Z-A | [Main Mission 35](Legends-Z-A-Main-Mission-35) |
| Change the scenes before the Ange fight | [Endgame Scenes](Legends-Z-A-Endgame-Scenes) |
| Change side mission scenes independently of trainer teams | [Side Missions 96 and 104](Legends-Z-A-Side-Missions-96-and-104) and [Side Missions 103 and 111](Legends-Z-A-Side-Missions-103-and-111) |
| Change the cutscene species and forms at the Old Building in Legends Z-A | [Main Mission 20](Legends-Z-A-Main-Mission-20) |
| Change which pokemon appear in the field in Legends Z-A Side Mission 70 | [Side Mission 70](Legends-Z-A-Side-Mission-70) |
| Edit existing Z-A clothing prices or shop lineup references | [Fashion Catalog](Legends-Z-A-Fashion-Catalog) |
| Editable YAML, technical exports, or imported records | [Game Dump](Game-Dump), [Editable YAML Game Dumps](Editable-YAML-Game-Dumps) and [Dump Importer](Dump-Importer) |
| Starting options or global and individual item chances in Sword and Shield | [Game Options](Game-Options) and [Held Item Chance](Held-Item-Chance) |
| Numeric Summary IVs and EVs, or Tera Blast behavior in Scarlet and Violet | [IV and EV Screen](Scarlet-and-Violet-IV-And-EV-Screen) and [Tera Blast](Scarlet-and-Violet-Tera-Blast) |
| PLA world events, economy, research, or gameplay rules | [Legends Arceus Overview](Legends-Arceus-Overview) |
| Review possible legacy trainer switching selections | [Fix AI Flags](Fix-AI-Flags) |
| Separate Titan combat replacements in Scarlet and Violet | [Titan Swapper](Titan-Swapper), under Beta Editors |
| Combine existing mods | [Mod Merger](Mod-Merger) |
| Find supported records, inspect their context, or organize project navigation | [[Workbench]] and [Record Search And Inspector](Record-Search-And-Inspector) |
| Check managed output, recover an interrupted write, or restore a checkpoint | [[Output Safety And Recovery]] |
| Browse completed output operations and recorded edits | [[History]] |
| Diagnose a blocked operation | Your game's Troubleshooting page, then [[Error Codes And Diagnostics]] |

Categories can be renamed and arranged in [Settings](Settings#editor-categories), with custom groups for frequently used editors.

**Workflows** is the searchable hub for supported editor workflows in the selected game. It keeps matching workflows visible while you search, shows pending work, and provides direct access to supported viewers and advanced editors. The sidebar remains the full catalogue, including standalone tools and utility destinations.

## Three Rules That Prevent Most Problems

1. **Keep the base dump clean.** KM Editor reads it as the trusted source for validation and reconstruction.
2. **Use a dedicated Output Root.** This is the mod layer KM Editor is allowed to update.
3. **Read the output plan.** A valid edit can still conflict with another mod if both own the same file.

Selecting another game resets project-scoped data. After changing any project path, select **Validate Paths** to reset and reload data from that project. This includes changing only the Output Root: validation makes every editor read the newly selected layered project. **Switch and Revert** keeps the validated project open while discarding the draft or pending session named by the warning.

## What KM Editor Protects

* Base RomFS and ExeFS files are read, not overwritten.
* Project data and edit sessions are isolated by game family.
* Normal edits are staged before output.
* Supported ordinary editor drafts are stored privately per project and bound to exact record and source identity.
* Row copy and paste accepts only compatible, project-scoped row schemas and revalidates the destination before committing an update.
* Record provenance shows whether data came from the clean base or the current output layer.
* Validation catches missing files, wrong game selections, invalid values, and known output conflicts before writing.
* Writers preserve fields and bytes outside the editor's verified ownership whenever the format supports targeted editing.
* Output Safety tracks proven KM-managed files separately from foreign, changed, or uncertain output, coordinates supported writers through one project output boundary, and blocks destructive actions when ownership cannot be rechecked.

This does not make every combination of mods compatible. If two mods replace the same file, review the plan and use the appropriate Mod Merger where one is available.

## Language And Updates

The interface is available in English, Spanish, French, German, Russian, Ukrainian, and Simplified Chinese. [[Settings]] explains the difference between translated interface text and game data.

Installed desktop builds check for updates after launch and mark Settings when a newer release is available. The check does not interrupt startup or rewrite your base files or output projects. See [[Installing and Updating]] for installer, updater, and uninstaller behavior.

## Keep Reading

* [[Project Setup]] for paths, validation, and output modes.
* [[Editing Workflow]] for drafts, sessions, and advanced editor behavior.
* [[Changes and Apply]] for validation, plans, and writing output.
* [[Workbench]] for project tools, read only analysis, and guided proposals.
* [[Output Safety And Recovery]] for integrity, recovery, cleanup, checkpoints, and relocation.
* [[Error Codes And Diagnostics]] when a normal diagnostic is not enough.

To combine existing mods, start with [Mod Merger](Mod-Merger). New projects can also explore [Pokemon restoration](Restore-Missing-Pokemon), [outdoor camera controls](Camera-Control), or [Blueberry rewards](BBQ-Rewards). Join [KM Hub on Discord](https://discord.gg/ess4reb5eB) for community updates and discussion.
