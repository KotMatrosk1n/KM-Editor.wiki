# Legends Arceus Space Time Distortions

Space Time Distortions edits supported existing encounter tables, spawn counts, and item selections inside PLA's field archive. It does not schedule distortions or replace their progression conditions.

## How To Use It

After [PLA setup with compression support](Legends-Arceus-Overview#project-setup), open Space Time Distortions. Select the encounter, spawn count, or item tab, inspect the record's shared consumers, and Start Editing. Stage, Review, and Apply through Changes.

## Encounter And Spawn Values

Supported encounters use the same species/form choices, level inheritance, effort levels, perfect IV counts, and time/weather weight semantics as [Wild Encounters](Legends-Arceus-Wild-Encounters). Level 0 inherits table bounds; effort -1 inherits the default.

Qualified spawn counts range from 1 through 4. The minimum cannot exceed the maximum. Existing links, placements, special profiles, and progression conditions remain unchanged.

## Item Selections

Item records expose existing item slots and relative selection weights. They do not contain a quantity field. Changing a weight is not the same as changing how many items a pickup awards.

For example, weights of 2 and 6 express a 1:3 relationship among those item choices. Other eligible choices still contribute to the total. The editor preserves protected special item records and selection identities.

## Shared Output And Limits

Encounter, spawn, and item edits compose into one write to `bin/archive/field/resident_release.gfpak`. The writer retains unchanged compressed members and opaque data, verifies changed payloads after compression, and checks source and output again before writing.

Shared tables affect every linked consumer. Changing the same field from another supported editor replaces its earlier pending value; it does not create a second independent encounter.

Tables, slots, and groups cannot be added, removed, or reordered. Distortion timing settings remain unavailable. The archive's 64 MiB limit applies, and repeated edits can grow it because earlier payload bytes are preserved. A stale Review must be repeated before Apply.

Related: [Outbreaks](Legends-Arceus-Outbreaks), [Weather and Gameplay Rules](Legends-Arceus-Weather-And-Gameplay-Rules), and [Output Safety and Recovery](Output-Safety-And-Recovery).
