# Legends Arceus Overview

KM Editor 2.6.7 adds dedicated editors for Pokemon Legends Arceus 1.1.1. Edit the supported game records, review the combined output, and keep the clean game files separate from your mod.

## Project Setup

1. Choose **Pokemon Legends Arceus** in the Welcome Hub.
2. Select matching 1.1.1 Base RomFS and Base ExeFS folders in Project Setup. Base ExeFS must contain the supported `main`.
3. Choose a separate Output Root, then **Validate Paths**.
4. For archive editors or model preparation, select a PLA compression support folder containing `oo2core_8_win64.dll`. The browse and Find controls help locate it. Loose table editing and audio browsing do not require this runtime.
5. Open an available editor, choose **Start Editing**, change supported fields, and Stage. Review the combined Changes before Apply.

PLA writes standalone `romfs/` output and, for Type Chart, `exefs/main`. Trinity Mod Manager and Trinity Bypass output modes are not supported for PLA.

## Choose An Editor

| Goal | Guide |
| --- | --- |
| Stats, learnsets, mastery, evolutions, and tutors | [Pokemon Editor](Legends-Arceus-Pokemon-Editor) |
| Move power, styles, and action speed | [Moves Editor](Legends-Arceus-Moves-Editor) |
| Messages and game labels | [Text Editor](Legends-Arceus-Text-Editor) |
| Existing parties, gift fields, and static encounters | [Trainers and event records](Legends-Arceus-Trainers-Editor) |
| Items, recipes, shops, drops, tasks, and ranks | [Economy and Research](Legends-Arceus-Economy-And-Research) |
| Ordinary encounters, Alpha traits, and spawn counts | [Wild Encounters](Legends-Arceus-Wild-Encounters) |
| Outbreaks and massive outbreaks | [Outbreaks](Legends-Arceus-Outbreaks) |
| Distortion encounters and items | [Space Time Distortions](Legends-Arceus-Space-Time-Distortions) |
| Area weather, capture, friendship, shiny bonuses, and prices | [Weather and Gameplay Rules](Legends-Arceus-Weather-And-Gameplay-Rules) |
| Type matchups | [Type Chart](Legends-Arceus-Type-Chart) |
| Pokemon models and supported asset edits | [3D Model Editor](3D-Model-Editor#legends-arceus) |
| Listen to recordings | [Sound Studio](Sound-Studio#legends-arceus) |
| Reusable data and background preparation | [Data Cache](Legends-Arceus-Data-Cache) |

## Sources And Shared Output

PLA keeps its own formats and mechanics. A supported output file takes precedence over its Base counterpart. Pending edits compose on that effective source rather than replacing the complete project with a clean dump.

For example, a Pokemon stat change and a weather change can share one reviewed transaction even though the former writes a loose table and the latter updates a field archive. Several edits to members of the same archive become one archive write. Changes after Review require another Review; failed writes use the existing rollback and recovery boundary.

History and checkpoints describe output operations. Deleting generated output does not replay old edits: a fresh Apply creates what the current pending session needs. See [Output Safety and Recovery](Output-Safety-And-Recovery).

## Availability And Limits

The editor preserves protected story conditions, special roles, unknown fields, and unsupported resource structures. Seeing a record does not make every field editable. Unsupported controls remain unavailable rather than borrowing another game's semantics.

PLA does not currently offer Mod Merger, Game Dump/YAML import, generic executable patches, full starter replacement, quest authoring, or audio replacement. Workbench navigation and saved locations do not imply that every analysis tool has a PLA data provider. Use the availability shown by the selected tool.

For path, source, or protected field failures, start with [Legends Arceus Troubleshooting](Legends-Arceus-Troubleshooting).
