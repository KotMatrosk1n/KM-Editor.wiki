# Sword And Shield Overview

KM Editor's Sword and Shield workspace is for people building LayeredFS-style data, script, encounter, economy, and executable mods while keeping clean base files untouched.

Basic [Mod Merger](Mod-Merger) is available from Tools before project validation and does not require an original dump. Advanced uses matching original files, with compression support where required. The project setup requirements below apply to ordinary game data editing.

## What You Need

- A clean Base RomFS folder.
- A clean Base ExeFS folder. Every project validates it; tools that inspect or patch the executable also require a supported build.
- A separate writable Output Root.
- The correct game selection: Sword and Shield use different files and some different executable layouts.
- A save file only for viewers or tools that explicitly ask for one.

Start with [[Project Setup]], choose the game, enter the paths, and use **Validate Paths**. Validate again whenever the Output Root changes.

## The Project Model

KM Editor reads clean base data, then overlays any existing generated output when it builds the project view. A draft is only an interface value. Staging turns supported draft fields into pending changes, and Apply writes the reviewed override files.

```mermaid
flowchart LR
    A["Clean Base RomFS and Base ExeFS"] --> C["Validated project view"]
    B["Existing Output Root overrides"] --> C
    C --> D["Editor draft"]
    D --> E["Staged field or feature changes"]
    E --> F["Reviewed change plan"]
    F --> G["Generated Output Root files"]
    G --> C
```

This model explains two important behaviors. Changing a draft does not write a file, and changing Output Root requires validation because the current source layer may have changed.

## How The Workspace Is Organized

| Area | What it is for | Examples |
| --- | --- | --- |
| Core editors | Pokemon, moves, items, trainers, text, behavior, and overworld objects | [[Pokemon Editor]], [[Items Editor]], [[Placement Editor]] |
| Encounters and Pokemon sources | Wild, fixed, gifted, traded, rental, and raid Pokemon | [[Wild Encounters Editor]], [[Static Encounters Editor]], [[Rental Pokemon Editor]], [[Raid Battles Editor]] |
| Economy | Shops, regular or bonus raid rewards, and Battle Cafe rewards | [[Shops Editor]], [[Raid Rewards Editor]], Battle Cafe Rewards |
| Tools | Model editing, audio playback, generation, merging, and export/import work | [[Randomizer]], [[Mod Merger]], [[Game Dump]], [3D Model Editor](3D-Model-Editor), [Sound Studio](Sound-Studio) |
| Hooks and advanced editors | Coordinated script or executable behavior | [[Bag Hook]], [[Catch Cap Editor]], [[Royal Candy]] |

The sidebar lists the public workflows supported for the selected game. A workflow that cannot use the current project may stay visible with a diagnostic, while a workflow marked unavailable is hidden. Standalone tools such as Randomizer remain visible and explain any missing requirements on their own pages. A missing editor is not enabled by a hidden switch.

## Battle Cafe Rewards

Battle Cafe Rewards edits the verified 23-row reward table. Each row can choose one supported item and separate percentages for Dwight, Bernard, and Richard. Partial drafts can be staged, but review requires each owner's complete percentage total to equal 100 and every reward row to use a unique item.

The editor identifies exact trainer-owner branches rather than inventing city labels. It does not claim complete runtime scene availability. Source revision, row identity, and the reviewed output target are rechecked before writing.

[[Dynamax Adventures]] also includes a bounded Route Planner for previewing Max Lair seeds, searching for required encounter rows, and safely writing a reviewed seed to a configured save.

## Battle Controls

[Trainer Whiteout](Trainer-Whiteout) and [Trainer Dynamax](Trainer-Dynamax) are Beta editors for defeat handling and independent player and opponent Dynamax permissions. [Raid Dens](Raid-Dens) under Tools controls the complete den interaction. Each guide explains its trainer identity, target files and compatibility limits.

## Editing And Output

Normal editors stage changed records into one edit session. Review them in [[Changes and Apply]] before KM Editor writes Output Root files.

Some tools and advanced editors have their own stage, review, and apply panels because they own coordinated file sets. Standalone tools such as Randomizer and 60FPS Patch clearly show their direct output flow.

[[Gameplay Settings]] appears under Beta Editors for exact Sword and Shield 1.3.2 executables. Its Beta Native Gameplay Menu adds Experience Share, Experience Rate, and bounded Level Cap controls to **X > Options** for the verified battle and catch award paths. Installation, refresh, and removal use a dedicated package review.

For a first edit, choose one record with an obvious result, change one field, stage it, and read the plan before applying. For example, change one shop's ordered item list in [[Shops Editor]]. The plan should name that shop change; item prices and behavior should remain outside it. That small test confirms the selected game, source layer, and Output Root before you build a larger mod.

KM Editor never needs to modify clean Base RomFS or Base ExeFS. The Output Root represents the generated override layer. Existing output is read as part of the project, so changing that root changes what the editors should display after validation.

## Executable And Hook Caution

Sword and Shield use build-specific executable layouts. KM Editor verifies the game and build, assigns non-overlapping ownership to supported features, and blocks unknown bytes rather than guessing.

Use each feature's own install and uninstall action. Do not replace generated `exefs/main` or a build-specific patch with another mod without resolving the overlap. [[Hook Architecture]] explains the ownership model.

Bag Hook is a separate shared dependency for Royal Candy and Starting Items. Those startup grants can affect a save, so keep backups and treat them as install-and-keep features for an active playthrough.

Feature pages include their actual ownership boundary. A table editor usually owns rows or fields in RomFS data. A hook feature can own executable byte ranges, AMX cells, or a coordinated set of files. When two mods target the same boundary, merge order or an explicit conflict choice matters more than which tool was run first during editing.

## Where To Go Next

- [[Editing Workflow]] for the normal edit cycle.
- [[Changes and Apply]] for pending edits and output review.
- [[Sword and Shield Troubleshooting]] when something is missing, blocked, stale, or ineffective.
- [[Error Codes And Diagnostics]] when KM Editor produces a reportable error code.

Use [Marnie Wyndon Boosts](Marnie-Wyndon-Boosts) for cheering outcomes in the Wyndon battles. It preserves independent 60FPS timing, like [Fairy Gym Boosts](Fairy-Gym-Boosts).

## Starting Options, Held Items And AI Repair

[Game Options](Game-Options) sets stock starting values and hides individual selections. [Held Item Chance](Held-Item-Chance) edits three items and independent normal and boosted rates per Pokemon and form. Global Chances replaces all individual chance overrides without changing items; users can then add individual exceptions. Both editors belong to Advanced Editors and support the verified 1.3.2 builds. Installed Gameplay Settings packages must be refreshed and upgraded after either executable policy changes.

[Fix AI Flags](Fix-AI-Flags) is a Tools workflow for reviewed legacy switching candidates. [NPC Item Gift](NPC-Item-Gift) includes Mum's starting pocket money separately from bag item grants. [Trainers](Trainers-Editor) displays calculated base prize choices while retaining the stored rate.

[Editable YAML Game Dumps](Editable-YAML-Game-Dumps) exports supported editable records and imports them through their normal owners. It does not expose every standalone executable setting.

## Restoration And World Tools

[Dynamic Gym Leaders](Dynamic-Gym-Leaders) lets players choose their Gym Mission and opponent in two towns. [Weatherman](Weatherman) lets players change Wild Area weather at either entrance for a price and duration you set.

Use [Royal Gift and Mystery Gift](Royal-Gift-and-Mystery-Gift) to create badge rewards or gifts with your own codes. [Disable Poke Jobs and Y Comm](Disable-Poke-Jobs-and-Y-Comm) covers the separate toggles for the terminal and field menus.

[Restore Missing Pokemon](Restore-Missing-Pokemon) offers 298 regular species and forms and 91 Mega forms, all marked In testing. The catalog identifies which entries use your Scarlet and Violet, Legends Z-A, or Legends Arceus donor files. Use **Update Asset** to refresh an owned restoration or bring a supported external installation under KM Editor management.

[Shaking Trees](Shaking-Trees) edits item pools, shared encounters, and risk and quantity rules. You can search for trees by eligible drop item.

[Hyper Training](Hyper-Training) supports payment items and an optional Pokemon Center service. [Obedience Level](Obedience-Level) edits traded Pokemon limits separately from Catch Cap. [Camera Control](Camera-Control), [Camera Hook](Camera-Hook), and [Battle Items](Battle-Items) explain the added outdoor camera, settings delivery, and player Bag restriction.
