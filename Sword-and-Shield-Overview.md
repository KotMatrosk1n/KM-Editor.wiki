# Sword And Shield Overview

KM Editor's Sword and Shield workspace is for people building LayeredFS-style data, script, encounter, economy, and executable mods while keeping clean base files untouched.

## What You Need

- A clean Base RomFS folder.
- A clean Base ExeFS folder for tools that inspect or patch the executable.
- A separate writable Output Root.
- The correct game selection: Sword and Shield use different files and some different executable layouts.
- A save file only for viewers or tools that explicitly ask for one.

Start with [[Project Setup]], choose the game, enter the paths, and use **Validate Paths**. Validate again whenever the Output Root changes.

## How The Workspace Is Organized

| Area | What it is for | Examples |
| --- | --- | --- |
| Core editors | Pokemon, moves, items, trainers, text, behavior, and overworld objects | [[Pokemon Editor]], [[Items Editor]], [[Placement Editor]] |
| Encounters and Pokemon sources | Wild, fixed, gifted, traded, rental, and raid Pokemon | [[Wild Encounters Editor]], [[Static Encounters Editor]], [[Rental Pokemon Editor]], [[Raid Battles Editor]] |
| Economy | Shops and regular or bonus raid rewards | [[Shops Editor]], [[Raid Rewards Editor]] |
| Tools | Standalone generation, merging, filtering, and export/import work | [[Randomizer]], [[Mod Merger]], [[Game Dump]] |
| Hooks and advanced editors | Coordinated script or executable behavior | [[Bag Hook]], [[Catch Cap Editor]], [[Royal Candy]] |

The sidebar lists the public workflows supported for the selected game. A workflow that cannot use the current project may stay visible with a diagnostic, while a workflow marked unavailable is hidden. Standalone tools such as Randomizer remain visible and explain any missing requirements on their own pages. A missing editor is not enabled by a hidden switch.

## Editing And Output

Normal editors stage changed records into one edit session. Review them in [[Changes and Apply]] before KM Editor writes Output Root files.

Some tools and advanced editors have their own stage, review, and apply panels because they own coordinated file sets. Standalone tools such as Randomizer and 60FPS Patch clearly show their direct output flow.

KM Editor never needs to modify clean Base RomFS or Base ExeFS. The Output Root represents the generated override layer. Existing output is read as part of the project, so changing that root changes what the editors should display after validation.

## Executable And Hook Caution

Sword and Shield use build-specific executable layouts. KM Editor verifies the game and build, assigns non-overlapping ownership to supported features, and blocks unknown bytes rather than guessing.

Use each feature's own install and uninstall action. Do not replace generated `exefs/main` or a build-specific patch with another mod without resolving the overlap. [[Hook Architecture]] explains the ownership model.

Bag Hook is a separate shared dependency for Royal Candy and Starting Items. Those startup grants can affect a save, so keep backups and treat them as install-and-keep features for an active playthrough.

## Where To Go Next

- [[Editing Workflow]] for the normal edit cycle.
- [[Changes and Apply]] for pending edits and output review.
- [[Sword and Shield Troubleshooting]] when something is missing, blocked, stale, or ineffective.
- [[Error Codes And Diagnostics]] when KM Editor produces a reportable error code.
