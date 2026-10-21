# Legends Arceus Type Chart

Type Chart edits the 18 by 18 matchup grid for PLA 1.1.1 while preserving PLA's combined damage rules. It is not a port of the Sword and Shield damage model.

## How To Use It

Validate matching Base RomFS and Base ExeFS folders, open Type Chart, and Start Editing. Choose an attacking row and defending column, change the matchup, and Stage. Review and Apply with other supported PLA edits if needed.

Individual cells can be immune, resisted, neutral, or super effective. Base restoration returns the chart's supported values without removing independent output changes.

## Stored Values And Combined Damage

The 324 cells are stored as bytes in `exefs/main`:

| Stored byte | Individual matchup |
| --- | --- |
| 0 | Immune |
| 2 | Resisted |
| 4 | Neutral |
| 8 | Super effective |

PLA combines those values using its own rules. Two weaknesses produce 2.5 times damage, not 4 times. Two resistances produce 0.4 times damage, not one quarter. A weakness and resistance cancel, and duplicate defensive types are not counted twice.

For example, making an attacking type super effective against both of a defender's distinct types still uses PLA's 2.5 multiplier. Editing the cells does not replace the combining function.

## Output Ownership

Only the chart's 324 bytes are owned by this editor. The writer verifies the supported executable identity, layout, checksums, table consumers, and protected neighboring code before producing output. Unrelated accepted bytes remain preserved.

A chart edit and loose RomFS edits can share one reviewed PLA transaction. Review checks both source namespaces. A changed source or output after Review requires another Review, and failed writes use the normal rollback boundary.

Unknown chart values, unsupported builds, altered protected instructions, and incompatible executable growth block editing. A matching displayed build ID alone is not sufficient proof of compatibility.

## Limits

This editor does not expose general instruction patching, inverse battle authoring, FPS, camera, or base shiny odds patches. Do not copy offsets or whole executables from another game.

Related: [PLA Overview](Legends-Arceus-Overview), [Changes and Apply](Changes-and-Apply), and [Output Safety and Recovery](Output-Safety-And-Recovery).
