# Legends Z-A Overview

Legends Z-A is an independent KM Editor game family with its own validation, cache, readers, editors, and output planning. Its editor state and output plans stay within Z-A workflow services.

Basic [Mod Merger](Mod-Merger) is available from Tools before project validation and does not require an original dump. Advanced uses matching original files, with compression support where required. The project setup requirements below apply to ordinary game data editing.

## Start Here

1. Select Legends Z-A in Project Setup.
2. Choose separate **Base RomFS** and **Base ExeFS** directories.
3. Configure the optional **Pokemon Legends Z-A Support Folder** to enable normal data editors and archive backed tools.
4. Choose an existing Output Root before writing changes.
5. Select **Validate Paths**, open an editor, stage changes, then review them before applying.

The Output Root is layered over the clean base project. When more than one supported loose layout contains the same virtual file, KM Editor uses the newest copy. It then falls back to a supported output archive, loose base files, and finally base archive data. Changing the Output Root and validating paths reloads editor data from the new project without requiring a game switch.

## The Z-A Editing Model

The editor always separates source resolution from output writing. It reads the effective project view, creates local drafts, turns saved drafts into pending changes, and only writes after a reviewed Output Plan is applied.

```mermaid
flowchart LR
    A["Newest supported loose output"] --> E["Effective project view"]
    B["Supported output archive"] --> E
    C["Loose base data"] --> E
    D["Base archive data"] --> E
    E --> F["Editor draft"]
    F --> G["Pending Changes"]
    G --> H["Reviewed Output Plan"]
    H --> I["Output Root only"]
```

The arrows into the effective view are precedence choices, not files being merged blindly. The first supported source that owns a virtual file supplies that file. Editors then preserve fields or bytes outside their verified ownership when they prepare output.

A practical example is a TM move reassignment. The Items editor owns the item row, but the complete reviewed operation can also migrate Pokemon compatibility and update the disc icon. The editor plans those verified owners together; it does not treat the visible dropdown as an isolated number change.

## Editors

| Area | Pages |
| --- | --- |
| Pokemon data | [Pokemon](Legends-Z-A-Pokemon-Editor), [Trainers](Legends-Z-A-Trainers-Editor), [Moves](Legends-Z-A-Moves-Editor), [Items](Legends-Z-A-Items-Editor) |
| Encounters | [Wild](Legends-Z-A-Wild-Encounters-Editor), [Gift](Legends-Z-A-Gift-Pokemon-Editor), [Trade](Legends-Z-A-Trade-Pokemon-Editor), [Static encounter boundary](Legends-Z-A-Static-Encounters-Editor) |
| Opening cinematic | [Title Card](Legends-Z-A-Title-Card) |
| Local rewards and event access | [Mystery Gift](Legends-Z-A-Mystery-Gift) |
| Main Missions | [Main Mission 20](Legends-Z-A-Main-Mission-20), [Main Mission 35](Legends-Z-A-Main-Mission-35), [Endgame Scenes](Legends-Z-A-Endgame-Scenes) |
| Side Missions | [Side Mission 70](Legends-Z-A-Side-Mission-70), [Side Missions 96 and 104](Legends-Z-A-Side-Missions-96-and-104), [Side Missions 103 and 111](Legends-Z-A-Side-Missions-103-and-111) |
| World and economy | [Placement](Legends-Z-A-Placement-Editor), [Shops](Legends-Z-A-Shops-Editor), [[Text Viewer]] |
| Trainer systems | [Trainer identity and parties](Legends-Z-A-Trainers-Editor), Trainer Pools |
| Tools | [Game Dump](Legends-Z-A-Game-Dump), [Dump Importer](Legends-Z-A-Dump-Importer), [Mod Merger](Legends-Z-A-Mod-Merger), [Fashion Catalog](Legends-Z-A-Fashion-Catalog), [Game Tools](Game-Tools), [3D Model Editor](3D-Model-Editor), [Sound Studio](Sound-Studio), [[Settings]] |
| Advanced | [Fashion Unlock](Legends-Z-A-Fashion-Unlock), [Ange Fight](Legends-Z-A-Ange-Fight), [Dex Layout](Legends-Z-A-Dex-Layout), [Type Chart](Legends-Z-A-Type-Chart), [[Gameplay Settings]] |

Pokemon Data shows all real personal rows, including Pokemon not marked present. It edits personal rows, Pokédex placement, evolutions, learnsets, compatibility, and verified Alpha Moves for existing species and form mappings. Species pickers in trainers and encounter editors show only Pokemon marked present, so availability is managed in one place.

Wild Encounters separates shared Pokemon record editing from placement and spawner settings. It supports held items, traits, levels, Alpha settings, IVs, and moves while keeping unknown structural conditions and drop data visible and read only.

Use **Map silhouette** on a numbered Wild Zone spawner slot to control whether that slot contributes a pokemon silhouette to the map.

Moves edits runtime battle and timing data with separate Normal Move, Plus Move, and Boss Move variants. Timing profiles remain isolated inside their owning variant. Verified Boss Player Damage rows are separate again from Boss Move power, and the Boss owner panel links move data back to scripted controller selectors without pretending the move table owns controller choreography.

Wild Encounters also owns primary scripted-boss selector editing. The encounter's four stored move fields are hidden on those primary rows because they do not control the scripted action pool. Verified selector cells can change their Normal, Plus, or Boss target, while controller membership, phase or form scheduling, movement helpers, and script-only mechanics remain locked.

Items can restore a selected record from verified vanilla data, while physical TM move changes migrate Pokemon compatibility and synchronize the disc icon. Gift and Trade editors change received Pokemon payloads; script-owned request or encounter behavior remains outside those rows.

Text Viewer independently selects any of 11 Z-A game-text languages and exposes all 427 DAT message tables in each language. Search and the 12 verified source categories cover the complete inventory through 500-row pages; English contains 76,810 editable lines. DAT values are writable, while paired TBL keys and source context remain read only. Writable rows still enter the normal Changes review; browsing another language does not change KM Editor's interface.

Game Dump can export one explicit Z-A Text language or all 11 in one language-bearing output and uses the complete unpaged inventory. Its Scripted Bosses category includes 27 primary controllers and four supporter profiles. [Boss Actions](Legends-Z-A-Wild-Encounters-Editor#follower-actions-and-fixed-perch-spawns) gives each of the two Binacle groups its own three attacks.

[Main Mission 35](Legends-Z-A-Main-Mission-35) separates the guards in the lab and cutscene from the battle. [Endgame Scenes](Legends-Z-A-Endgame-Scenes) changes appearances before the Ange fight. Edit the scenes in [Side Missions 96 and 104](Legends-Z-A-Side-Missions-96-and-104) and [Side Missions 103 and 111](Legends-Z-A-Side-Missions-103-and-111) independently of the teams in Trainers.

[Main Mission 20](Legends-Z-A-Main-Mission-20) edits the species and form for all four supported cutscene slots at the Old Building. The dialogue uses the name of the pokemon that returns after the battles. The **Main Missions** section appears in the Legends Z-A workspace.

[Side Mission 70](Legends-Z-A-Side-Mission-70) edits the species and forms of Arbok and Glalie as they appear before and after the fights. Use **Trainers** for the Grunts’ battle parties.

[[Gameplay Settings]] installs Beta native in-game controls for the exact Legends Z-A 2.0.2 executable. Experience Share, Experience Rate, and bounded Level Cap affect the two verified battle award paths. Candy, scripted, and other unlisted awards retain retail behavior.

## Trainer Identity, Pools, And Fashion

The Trainers editor can open the exact localized text entry used by a trainer name, class label, or Hyperspace archetype. It warns when one text entry is shared by several trainers. For trainers with a verified existing battle class pair, it can stage a two-field reassignment to another proven pair. This does not replace trainer appearance, models, introductions, throws, loss behavior, cameras, or music.

**Trainer Pools** displays synchronized Story and Infinity pool mirrors and stages fixed-count identity swaps between compatible pool families. Trainer Pools and Trainers resolve their readable names from the same active project text and class data. Stable trainer identities, not display labels, determine the records that a swap changes. A swap changes exact trainer references across every verified mirror while preserving pool size, row order, weights, tags, conditions, appearance IDs, AI data, and unknown fields. It cannot add or remove members, resize a pool, or promise a particular runtime selection.

**[Fashion Catalog](Legends-Z-A-Fashion-Catalog)** is listed under Tools and edits existing dress-up items, groups, hair and makeup entries, dress-up lineups, and salon lineups. Clothing purchase price is separate from category menu position. Category allocation and position remain read only; footwear subtype is editable only on supported footwear rows using source-proven choices. Selected-language names use the paired dress-up message data and loaded group or color relationships. Ambiguous identities remain explicit. Lineup replacement preserves shop identity, activation metadata, lineup size, conditions, and unexposed bytes. Creating catalog rows or growing lineups remains unsupported.

**[Game Tools](Game-Tools)** adds read-only Static Map Markers, Named Flag and Work Catalog, and Pokemon Resource Catalog views. They expose stored coordinates, names, and resource references with source context. They do not edit progression, read live save values, replace models, or prove runtime visibility.

## Output Choices

Stage on the editor page, then open **Changes** from the sidebar to review and choose an output layout.

* **Standalone** writes changed files under `romfs` and generates the matching descriptor.
* **Trinity Mod Manager** writes changed files as RomFS relative paths without a descriptor.
* **Trinity Bypass** writes changed files under `romfs` without a descriptor. Use it only when Trinity Bypass is already installed for the selected game.
* **Output for ZA Recomp** creates one `za-recomp` mod folder with the RomFS files and any supported executable patch. Enable **Code** in ZA Recomp for mods with executable edits.

Choose the layout expected by the tool that will load the output. Do not combine a descriptor from one layout with files from another.

Dex Layout includes the executable change in the reviewed plan when it changes the Regular Dex boundary. Ange Fight, Type Chart, and Fashion Unlock support Standalone and ZA Recomp through Changes. See [Changes and Apply](Changes-and-Apply) for packaging and installation.

## Safety Model

Editors preserve untouched data, validate mapped values before writing, and fail closed when a layout or required source cannot be proven safe. Existing rows are patched in place where possible. Documented growth operations rebuild the required structure while retaining untouched data. Read the diagnostics and Output Plan before applying.

This ownership model is why similarly named controls can have different scope:

| Change | Owner and effect |
| --- | --- |
| Move a Pokemon spawner | Placement transform only. Encounter Pokemon data is unchanged. |
| Edit a shared wild Pokemon row | Every linked placement that references that row sees the shared result. |
| Edit Weight | Selected spawner slot only. |
| Edit Overall Min or Max Count | Owning spawner population, including its mapped appearance objects. |
| Edit a primary boss action selector | Every verified controller profile sharing that selector cell receives the same target. |
| Swap Pokédex slots | Two occupied species exchange placement while both Pokédexes remain complete. |

When an editor cannot prove the owner, it shows the value as read only or blocks the operation instead of assigning a likely-looking file or row.

See also: [[Project Setup]], [[Editing Workflow]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].

Wild temperament and perception have their own [Behavior editor](Legends-Z-A-Behavior-Editor). Native alpha model scales are edited in [Pokemon](Legends-Z-A-Pokemon-Editor#alpha-size).

## Editable Dumps And Cache Reuse

[Game Dump](Legends-Z-A-Game-Dump) defaults to editable YAML across its available categories, including Behavior and supported Scripted Bosses fields. [Dump Importer](Legends-Z-A-Dump-Importer) stages those records through the existing validators with precise source locations for invalid fields. Technical exports and item price tables remain supported.

[Data Cache](Legends-Z-A-Data-Cache) retains matching prepared progress across project reopenings and retries brief metadata publication locks. Current output stays separate from persistent base data.
