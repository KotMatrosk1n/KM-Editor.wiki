# Scarlet And Violet Overview

Scarlet and Violet use a dedicated editor family in KM Editor. Their data layout, cache, validation, and output rules are separate from the other supported games, so the project should always be opened with the matching game selected.

## Start With A Valid Project

For normal data editors, provide:

* A clean Base RomFS with both `arc/data.trpfd` and `arc/data.trpfs`.
* An Output Root where KM Editor may read existing layered files and write new output.
* Scarlet or Violet selected as the game.
* A successful **Validate Paths** result with Scarlet and Violet data support ready.

Advanced executable editors also require a clean Base ExeFS containing a supported `main` build. Keep base files separate from generated output.

## Editor Groups

| Area | Workflows |
| --- | --- |
| Pokemon data | [[Pokemon|Scarlet-and-Violet-Pokemon-Editor]], [[Moves|Scarlet-and-Violet-Moves-Editor]], [[Items|Scarlet-and-Violet-Items-Editor]], [[Trainers|Scarlet-and-Violet-Trainers-Editor]], [[Text Viewer]] |
| Encounters | [[Wild Encounters|Scarlet-and-Violet-Wild-Encounters-Editor]], [[Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Tera Raids|Scarlet-and-Violet-Tera-Raids-Editor]], [[Gift Pokemon Editor]], [[Trade Pokemon Editor]] |
| World and economy | [[Placement|Scarlet-and-Violet-Placement-Editor]], [[Shops|Scarlet-and-Violet-Shops-Editor]] |
| Project tools | [[Data Cache|Scarlet-and-Violet-Data-Cache]], [[Mod Merger|Scarlet-and-Violet-Mod-Merger]], [[Game Dump]], [[Dump Importer]] |
| Advanced executable editors | [[Type Chart|Scarlet-and-Violet-Type-Chart]], [[Fashion Unlock|Scarlet-and-Violet-Fashion-Unlock]], [[Hyperspace Bypass|Hyperspace-Bypass]] |

## Base Data, Layered Data, And Cache

Normal editors read virtual game paths from the Base RomFS. If the Output Root already contains a supported loose file for the same path, that layered file takes precedence. This lets an existing project continue from its current output instead of silently reverting to base data.

The Scarlet and Violet cache accelerates base archive access. Output Root data is intentionally outside the persistent cache key, so changing or applying output cannot leave a cached layered file behind. See [[Scarlet And Violet Data Cache|Scarlet-and-Violet-Data-Cache]] for the available modes and cleanup behavior.

## Output Modes

| App action | What KM Editor writes | Best fit |
| --- | --- | --- |
| Output as Standalone | Loose files under `romfs/...` plus a patched `romfs/arc/data.trpfd` | A self contained output folder |
| Output for Trinity Mod Manager | RomFS relative files such as `world/data/...` without a descriptor patch | A folder to process through Trinity Mod Manager |
| Output for Trinity Bypass | Loose files under `romfs/...` without a descriptor patch | A project where Trinity Bypass is already installed |

Normal data edits are staged in [[Changes and Apply]] and can be reviewed before output. Advanced executable editors use their own local review and apply controls, offer only **Output as Standalone**, and preserve other supported executable edits in the same generated `main`.

## Safe Working Habits

* Keep an untouched Base RomFS and Base ExeFS.
* Review source and layer labels before changing shared tables.
* Use a clean Output Root when diagnosing a conflict.
* Validate after changing the selected game or any project path.
* Review pending changes before applying them.
* Use an editor's uninstall action for advanced executable patches instead of deleting or replacing `main` by hand.

For symptom based recovery steps, see [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].
