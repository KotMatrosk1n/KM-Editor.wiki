# KM Editor

KM Editor is a desktop editor for Pokemon Sword, Pokemon Shield, Pokemon Scarlet, Pokemon Violet, and Legends Z-A mod projects. The goal is simple: make serious data editing feel understandable, reviewable, and a lot less like poking a mystery binary with a stick and hoping the save button was in a good mood.

It edits through a safer LayeredFS workflow. You pick a game, validate your clean base files, inspect the records, stage edits, review the changes, validate them, and then apply the final output. Your base dump stays clean. The editor tells you where records came from. It shows diagnostics when something looks wrong. Wild idea, apparently.

Sword and Shield have the broadest editor and advanced patch coverage. Scarlet and Violet and Legends Z-A each use their own game data services, caches, and output planning so projects stay separated even though they share the same desktop workflow.

## What KM Editor Is Good At

| Strength | What that means for you |
| --- | --- |
| Safer project setup | KM Editor verifies the selected game and clean base files before editors open. Changing Output Root and validating paths reloads every affected editor from the new project. |
| Review before writing | Normal editors stage changes into one session. You can remove mistakes, validate the plan, and inspect output before anything is written. |
| Clear record context | Search, readable labels, sprites, projected trainer stats, and source provenance make large game tables easier to understand. |
| Game specific handling | Sword and Shield, Scarlet and Violet, and Legends Z-A use separate readers and services instead of forcing different games through one data model. |
| Controlled output | Clean base files remain untouched. Supported workflows write standalone LayeredFS output, with Trinity output choices available for Scarlet and Violet and Legends Z-A. |
| Practical diagnostics | Validation messages and [[Error Codes And Diagnostics]] explain what needs attention before an edit becomes output. |

### Choose Your Game

| Game family | Best place to start | Standout coverage |
| --- | --- | --- |
| Sword and Shield | [[Project Setup]], then the core editor or tool you need | The broadest data editor coverage, raids, encounters, Randomizer, Mod Merger, save viewers, and reviewed ExeFS or hook based Advanced Editors. |
| Scarlet and Violet | [[Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]] or [[Data Cache|Scarlet-and-Violet-Data-Cache]] | Pokemon, trainers, moves, items, encounters, placement, shops, Tera Raids, Type Chart, Fashion Unlock, Hyperspace Bypass, and Trinity output choices. |
| Legends Z-A | [[Legends Z-A Overview|Legends-Z-A-Overview]] | Separate Z-A Pokemon, trainer, move, item, encounter, placement, text, dump, merge, type chart, and cache workflows with readable location and scenario grouping. |

### Common Jobs

| If you want to | Start here |
| --- | --- |
| Rebalance Pokemon, moves, trainers, or items | Open the matching game editor under Editors And Viewers below. |
| Change encounters, gifts, trades, raids, or shops | Choose the matching encounter, Pokemon source, or economy editor for your game. |
| Import, export, randomize, or combine larger changes | Use [[Game Dump]], [[Dump Importer]], [[Randomizer]], or the game specific [[Mod Merger]]. |
| Change executable behavior | Use a supported Advanced Editor and review its owned output inside that workflow. |
| Understand what will be written | Open [[Changes and Apply]] and review provenance, diagnostics, and the output plan. |

KM Editor can display its interface in English, Spanish, French, German, Russian, Ukrainian, and Simplified Chinese. See [[Language Settings]] for the boundary between app text and localized game text. Native builds can also check for app updates from Settings.

## The Normal Flow

```mermaid
flowchart LR
    A["Choose a supported game"] --> B["Validate clean base files"]
    B --> C["Pick a LayeredFS output root"]
    C --> D["Open an editor"]
    D --> E["Save edits into a session"]
    E --> F["Changes"]
    F --> G["Validate and review"]
    G --> H["Apply LayeredFS output"]
```

1. Open KM Editor and choose the game you are editing.
2. Go to [[Project Setup]] and select the required clean base files plus an output root.
3. Validate paths. If the selected game and files do not match, the editors stay hidden.
4. Open an editor or viewer from the sidebar.
5. Press Edit, make changes, and save those changes into the active session.
6. For normal editors, go to [[Changes and Apply]], remove anything you do not want, validate the session, review the plan, and apply it.

That sounds like a few steps because it is. The point is to know what is going to happen before it happens.

Some Advanced Editors and Tools keep staging, validation, review, apply, and diagnostics inside their own page when the patch needs tighter ownership. [[Profanity Filter]], [[Type Chart|Scarlet-and-Violet-Type-Chart]], and [[Hyperspace Bypass]] use that self contained flow.

## Editors And Viewers

### Sword And Shield

#### Viewers

* [[Text Viewer]]
* [[Flagwork and Save Viewers]]

#### Core Editors

* [[Pokemon Editor]]
* [[Trainers Editor]]
* [[Moves Editor]]
* [[Items Editor]]
* [[Placement Editor]]
* [[Behavior Editor]]

#### Encounters And Pokemon Sources

* [[Wild Encounters Editor]]
* [[Static Encounters Editor]]
* [[Gift Pokemon Editor]]
* [[Trade Pokemon Editor]]
* [[Rental Pokemon Editor]] (WIP)
* [[Raid Battles Editor]]

#### Economy

* [[Shops Editor]]
* [[Raid Rewards Editor]]
* [[Raid Bonus Rewards Editor]]

#### Tools

* [[60FPS Patch]]
* [[Profanity Filter]]
* [[Randomizer]]
* [[Game Dump]]
* [[Dump Importer]]
* [[Mod Merger]]

#### Hooks

* [[Hook Architecture]]
* [[ExeFS Patches]]
* [[Bag Hook]]

#### Advanced Editors

* [[Royal Candy]]
* [[Starting Items]]
* [[NPC Item Gift]]
* [[Catch Cap Editor]]
* [[IV Screen]]
* [[Hyper Training]]
* [[Shiny Rate]]
* [[Type Chart]]
* [[Fairy Gym Boosts]]
* [[Fashion Unlock]]
* [[Gym Uniform Removal]]
* [[Dynamax Adventures]]

### Scarlet And Violet

#### Core Editors

* [[Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]]
* [[Trainers Editor|Scarlet-and-Violet-Trainers-Editor]]
* [[Moves Editor|Scarlet-and-Violet-Moves-Editor]]
* [[Items Editor|Scarlet-and-Violet-Items-Editor]]
* [[Text Viewer]]
* [[Placement Editor|Scarlet-and-Violet-Placement-Editor]]

#### Encounters And Pokemon Sources

* [[Gift Pokemon Editor]]
* [[Trade Pokemon Editor]]
* [[Static Encounters Editor|Scarlet-and-Violet-Static-Encounters-Editor]]
* [[Wild Encounters Editor|Scarlet-and-Violet-Wild-Encounters-Editor]]
* [[Tera Raids Editor|Scarlet-and-Violet-Tera-Raids-Editor]]

#### Economy

* [[Shops Editor|Scarlet-and-Violet-Shops-Editor]]

#### Tools

* [[Game Dump]]
* [[Mod Merger|Scarlet-and-Violet-Mod-Merger]]
* [[Data Cache|Scarlet-and-Violet-Data-Cache]]

#### Advanced Editors

* [[Type Chart|Scarlet-and-Violet-Type-Chart]]
* [[Fashion Unlock|Scarlet-and-Violet-Fashion-Unlock]]
* [[Hyperspace Bypass]]

### Legends Z-A

#### Overview

* [[Legends Z-A Overview|Legends-Z-A-Overview]]
* [[Data Cache|Legends-Z-A-Data-Cache]]

#### Core Editors

* [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]]
* [[Trainers Editor|Legends-Z-A-Trainers-Editor]]
* [[Moves Editor|Legends-Z-A-Moves-Editor]]
* [[Items Editor|Legends-Z-A-Items-Editor]]
* [[Text Viewer]]
* [[Placement Editor|Legends-Z-A-Placement-Editor]]

#### Encounters And Pokemon Sources

* [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]]
* [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]]
* [[Gift Pokemon Editor|Legends-Z-A-Gift-Pokemon-Editor]]
* [[Trade Pokemon Editor|Legends-Z-A-Trade-Pokemon-Editor]]

#### Economy

* [[Shops Editor|Legends-Z-A-Shops-Editor]]

#### Tools

* [[Game Dump|Legends-Z-A-Game-Dump]]
* [[Dump Importer|Legends-Z-A-Dump-Importer]]
* [[Mod Merger|Legends-Z-A-Mod-Merger]]
* [[Data Cache|Legends-Z-A-Data-Cache]]

#### Advanced Editors

* [[Type Chart|Legends-Z-A-Type-Chart]]

## Why The Extra Review Step Exists

Old style editors love to make every page its own little cliff edge. KM Editor tries not to do that. Most editors save into an edit session, and the Changes page is where the session gets reviewed and applied. That gives you room to make several related edits, remove the one bad idea, validate the rest, and only then write output.

Advanced Editors can use a tighter page local flow when they need to stage and apply one owned patch without feeding the shared Changes queue.

See [[Editing Workflow]] for the full version.
