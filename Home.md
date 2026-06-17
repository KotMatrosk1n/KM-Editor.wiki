# KM Editor

KM Editor is a desktop editor for Pokemon Sword and Pokemon Shield mod projects. The goal is simple: make serious data editing feel understandable, reviewable, and a lot less like poking a mystery binary with a stick and hoping the save button was in a good mood.

It edits through a safer LayeredFS workflow. You pick Sword or Shield, validate your clean RomFS and ExeFS, inspect the records, stage edits, review the changes, validate them, and then apply the final output. Your base dump stays clean. The editor tells you where records came from. It shows diagnostics when something looks wrong. Wild idea, apparently.

## What KM Editor Is Good At

- Editing Pokemon Sword and Pokemon Shield projects from one app.
- Verifying that the selected game actually matches the base ExeFS before editors appear.
- Remembering validated paths separately for Sword and Shield, while still requiring validation after a game switch.
- Writing to a LayeredFS output root instead of touching the clean base files.
- Showing source provenance so you can see the file, layer, and state behind a record.
- Staging edits into a reviewable session before anything gets written.
- Letting you remove one pending change without throwing away the whole session.
- Validating edits before apply, because silent bad output is not a feature.
- Showing [[Error Codes And Diagnostics]] when something needs user action or a reportable crash code.
- Searching large tables for Pokemon, moves, items, trainers, encounters, raids, shops, placement objects, and behavior profiles.
- Using smart option inputs for Pokemon, forms, moves, items, abilities, natures, and similar indexed values.
- Showing nature stat effects directly in dropdowns, like `Adamant (+Atk/-Sp.Atk)`.
- Showing Pokemon sprites with sensible fallback behavior for forms and gendered labels.
- Handling Sword and Shield aware encounter, raid, gift, and trade data, with Rental Pokemon parked as WIP until its runtime safety work is finished.
- Managing advanced hook workflows through reserved ownership rules so Catch Cap, Hyper Training, Type Chart, Fashion Unlock, Gym Uniform Removal, IV Screen, Bag Hook, Royal Candy, and Starting Items do not overwrite each other.
- Installing Bag Hook as a shared startup item grant surface with 20 tracked slots.
- Customizing Royal Candy behavior and startup items from reviewed Advanced Editor flows.
- Editing Catch Cap values with both trainer card display and runtime capture gate patches.
- Changing the Battle Tower Hyper Training NPC minimum level cutoff with [[Hyper Training]].
- Randomizing Pokemon, encounter, raid reward, and type chart data with reproducible [[Randomizer]] seeds.
- Editing the Sword and Shield type-effectiveness table with [[Type Chart]].
- Editing Fairy Gym quiz boost and drop outcomes with [[Fairy Gym Boosts]].
- Unlocking fashion ownership checks at runtime with [[Fashion Unlock]].
- Keeping the player's current outfit during gym challenges and gym leader battles with [[Gym Uniform Removal]].
- Inspecting Dynamax Adventures data, planning rental and route seeds, and safely editing proven normal route Pokemon rows with [[Dynamax Adventures]].
- Merging compatible RomFS file changes from two mod folders through [[Mod Merger]].
- Checking for native app updates from Settings on builds that include the updater.

## The Normal Flow

```mermaid
flowchart LR
    A["Choose Sword or Shield"] --> B["Validate clean base RomFS and ExeFS"]
    B --> C["Pick a LayeredFS output root"]
    C --> D["Open an editor"]
    D --> E["Save edits into a session"]
    E --> F["Changes"]
    F --> G["Validate and review"]
    G --> H["Apply LayeredFS output"]
```

1. Open KM Editor and choose Pokemon Sword or Pokemon Shield.
2. Go to [[Project Setup]] and select your base RomFS, base ExeFS, and output root.
3. Validate paths. If the selected game and files do not match, the editors stay hidden.
4. Open an editor or viewer from the sidebar.
5. Press Edit, make changes, and save those changes into the active session.
6. Go to [[Changes and Apply]], remove anything you do not want, validate the session, review the plan, and apply it.

That sounds like a few steps because it is. The point is to know what is going to happen before it happens.

## Editors And Viewers

### Viewers

- [[Text Viewer]]
- [[Flagwork and Save Viewers]]

### Core Editors

- [[Pokemon Editor]]
- [[Trainers Editor]]
- [[Moves Editor]]
- [[Items Editor]]
- [[Placement Editor]]
- [[Behavior Editor]]

### Encounters And Pokemon Sources

- [[Wild Encounters Editor]]
- [[Static Encounters Editor]]
- [[Gift Pokemon Editor]]
- [[Trade Pokemon Editor]]
- [[Rental Pokemon Editor]] (WIP)
- [[Raid Battles Editor]]

### Economy

- [[Shops Editor]]
- [[Raid Rewards Editor]]
- [[Raid Bonus Rewards Editor]]

### Tools

- [[Randomizer]]
- [[Spreadsheet Import]]
- [[Mod Merger]]

### Hooks

- [[Hook Architecture]]
- [[Bag Hook]]

### Advanced Editors

- [[Royal Candy]]
- [[Starting Items]]
- [[Catch Cap Editor]]
- [[IV Screen]]
- [[Hyper Training]]
- [[Type Chart]]
- [[Fairy Gym Boosts]]
- [[Fashion Unlock]]
- [[Gym Uniform Removal]]
- [[Dynamax Adventures]]

## Why The Extra Review Step Exists

Old style editors love to make every page its own little cliff edge. KM Editor tries not to do that. Editors save into an edit session, and the Changes page is where the session gets reviewed and applied. That gives you room to make several related edits, remove the one bad idea, validate the rest, and only then write output.

See [[Editing Workflow]] for the full version.
