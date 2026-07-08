# KM Editor

KM Editor is a desktop editor for Pokemon Sword, Pokemon Shield, Pokemon Scarlet, Pokemon Violet, and Legends Z-A mod projects. The goal is simple: make serious data editing feel understandable, reviewable, and a lot less like poking a mystery binary with a stick and hoping the save button was in a good mood.

It edits through a safer LayeredFS workflow. You pick a game, validate your clean base files, inspect the records, stage edits, review the changes, validate them, and then apply the final output. Your base dump stays clean. The editor tells you where records came from. It shows diagnostics when something looks wrong. Wild idea, apparently.

Sword and Shield currently have the broadest editor coverage. Scarlet and Violet support covers Pokemon Data, Moves, Items, Trainers, Gift Pokemon, Trade Pokemon, Placement, Static Encounters, Wild Encounters, Shops, Tera Raids, Text, Dump Importer, S/V Mod Merger, Type Chart, Data Cache, Fashion Unlock, and Hyperspace Bypass. Legends Z-A support covers Pokemon Data, Moves, Items, Trainers, Text, Placement, Wild Encounters, Static Encounters, Gift Pokemon, Trade Pokemon, Shops, Game Dump, Dump Importer, Mod Merger, Type Chart, and Z-A Data Cache.

## What KM Editor Is Good At

* Editing Pokemon Sword and Pokemon Shield projects from one app.
* Editing supported Pokemon Scarlet and Pokemon Violet data workflows from the same desktop shell.
* Editing supported Legends Z-A workflows with a separate Z-A project model.
* Switching the app UI between English, Spanish, French, German, Russian, and Ukrainian from [[Language Settings]].
* Verifying that the selected game matches the selected base files before editors appear.
* Remembering validated paths separately by game, while still requiring validation after a game switch.
* Writing to a LayeredFS output root instead of touching the clean base files.
* Showing source provenance so you can see the file, layer, and state behind a record.
* Staging edits into a reviewable session before anything gets written.
* Letting you remove one pending change without throwing away the whole session.
* Validating edits before apply, because silent bad output is not a feature.
* Showing [[Error Codes And Diagnostics]] when something needs user action or a reportable crash code.
* Searching large tables for Pokemon, moves, items, trainers, encounters, raids, shops, placement objects, and behavior profiles where those editors are supported.
* Using smart option inputs for Pokemon, forms, moves, items, abilities, natures, Tera types, and similar indexed values.
* Showing nature stat effects directly in dropdowns, like `Adamant (+Atk/-Sp.Atk)`.
* Showing Pokemon sprites with sensible fallback behavior for forms and gendered labels.
* Showing projected trainer party stats where KM Editor has enough Pokemon, form, level, nature, EV, and IV data to calculate them.
* Handling Sword and Shield aware encounter, raid, gift, and trade data, with Rental Pokemon parked as WIP until its runtime safety work is finished.
* Clearing individual Sword and Shield wild encounter slots while keeping encounter probability total checks in place.
* Handling Scarlet and Violet Pokemon, Moves, Items, Trainers, Gift Pokemon, Trade Pokemon, Placement, Static Encounters, Wild Encounters, Shops, and Tera Raids through Scarlet and Violet owned data readers.
* Outputting normal Scarlet and Violet editor changes as standalone LayeredFS files, Trinity Mod Manager files, or Trinity Bypass files.
* Editing the Scarlet and Violet type effectiveness table with [[Type Chart|Scarlet-and-Violet-Type-Chart]].
* Caching Scarlet and Violet Trinity metadata and warmed editor files with [[Data Cache|Scarlet-and-Violet-Data-Cache]] controls for faster repeated editor loads.
* Unlocking Scarlet and Violet dress-up ownership checks at runtime with [[Fashion Unlock|Scarlet-and-Violet-Fashion-Unlock]].
* Installing [[Hyperspace Bypass]] for Scarlet and Violet so Hyperspace Hole and Hyperspace Fury can pass their runtime user gate for any Pokemon.
* Handling Legends Z-A Pokemon, Moves, Items, Trainers, Text, Placement, Wild Encounters, Static Encounters, Gift Pokemon, Trade Pokemon, Shops, Game Dump, Dump Importer, Mod Merger, Type Chart, and Z-A Data Cache through Z-A owned readers and services.
* Browsing Legends Z-A Placement with grouped Pokemon spawners, item ball spawners, district labels, sector labels, and item names where KM Editor can resolve them.
* Browsing Legends Z-A Wild Encounters by numbered Wild Zone, outside Wild Zone district and sector, rooftop, boss, dungeon, mission, story event, and Dimension Wild groups where KM Editor can resolve them.
* Browsing Legends Z-A Static Encounters with cleaner list columns and readable scenario labels instead of every row being treated as generic scripted Pokemon.
* Editing Legends Z-A Items and Shops with real technical machine item rows, including high numbered TMs and taught move names from the item record.
* Showing real Legends Z-A Pokemon Data rows even when they are not marked present, while keeping other Z-A species pickers limited to present Pokemon.
* Editing held item evolution methods in Scarlet and Violet plus Legends Z-A with normal held item selectors.
* Outputting normal Legends Z-A editor changes as standalone LayeredFS files, Trinity Mod Manager files, or Trinity Bypass files.
* Caching Legends Z-A Trinity metadata, supported editor files, and discovered message tables with [[Data Cache|Legends-Z-A-Data-Cache]] controls for faster repeated editor loads.
* Managing Sword and Shield advanced hook workflows through reserved ownership rules so 60FPS Patch, Profanity Filter, Catch Cap, Hyper Training, Shiny Rate, Type Chart, Fashion Unlock, Gym Uniform Removal, IV Screen, Bag Hook, Royal Candy, and Starting Items do not overwrite each other.
* Installing Bag Hook as a shared startup item grant surface with 20 tracked slots.
* Customizing Royal Candy behavior and startup items from reviewed Advanced Editor flows.
* Editing fixed NPC, story, and trainer item gifts with [[NPC Item Gift]].
* Editing Catch Cap values with both trainer card display and runtime capture gate patches.
* Changing the Battle Tower Hyper Training NPC minimum level cutoff with [[Hyper Training]].
* Changing random shiny odds with [[Shiny Rate]].
* Installing a battle-safe [[60FPS Patch]] for Sword and Shield that keeps executable timing and move-effect BSEQ timing together.
* Installing [[Profanity Filter]] for Sword and Shield so player and Pokemon name input treats the checked profanity result as clean.
* Randomizing Pokemon, encounter, raid reward, and type chart data with reproducible [[Randomizer]] seeds.
* Exporting supported editor data through [[Game Dump]].
* Previewing and importing supported Sword and Shield dump files through [[Dump Importer]].
* Editing the Sword and Shield type effectiveness table with [[Type Chart]].
* Editing Fairy Gym quiz boost and drop outcomes with [[Fairy Gym Boosts]].
* Unlocking fashion ownership checks at runtime with [[Fashion Unlock]].
* Keeping the player's current outfit during gym challenges and gym leader battles with [[Gym Uniform Removal]].
* Inspecting Dynamax Adventures data, planning rental and route seeds, and safely editing proven normal route Pokemon rows with [[Dynamax Adventures]].
* Merging compatible Sword and Shield RomFS file changes from two mod folders through [[Mod Merger]].
* Merging multiple Scarlet and Violet folder or archive mods through [[Mod Merger|Scarlet-and-Violet-Mod-Merger]].
* Checking for native app updates from Settings on builds that include the updater, with download progress shown inside the update dialog.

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
