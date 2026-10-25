# Legends Arceus Wild Encounters

Wild Encounters edits existing PLA encounter tables and qualified spawn counts. It supports ordinary and supported Alpha profiles without replacing protected story encounters or creating new world placements.

## How To Use It

1. Validate PLA 1.1.1 and configure the [compression support folder](Legends-Arceus-Overview#project-setup).
2. Open Wild Encounters and choose the encounter or spawn count tab.
3. Search for a Pokemon or table. A matching slot keeps its complete table visible.
4. Start Editing, change available fields, and Stage. Review the combined table and archive changes before Apply.

## Stored Values

| Control | Meaning |
| --- | --- |
| Species and form | A supported identity for the existing slot |
| Level override 0 | Inherit the encounter table's bounds |
| Positive level override | Use that value while retaining existing Alpha or spawner bonuses |
| Effort level -1 | Inherit the game's default |
| Time/weather multiplier -1 | Inherit the species value |
| Time/weather multiplier 0 | Disable that condition |
| Positive multiplier | Relative weight, not a percentage |
| Spawn counts | Qualified minimum and maximum counts from 1 through 4, with minimum no greater than maximum |

Slot weights, supported effort levels, and guaranteed perfect IV counts remain separate from the profile's protected Alpha flags. Do not assume changing an effort value turns an ordinary slot into an Alpha.

For example, setting an eligible slot's rain multiplier to 0 prevents selection under that condition. It does not force rain in the area; [Weather](Legends-Arceus-Weather-And-Gameplay-Rules#weather) owns area weather selection.

## Shared Tables And Archive Output

Encounter groups show named regions and Pokemon summaries for their linked tables. Region searches accept the translated interface names without changing table identities or membership. Outbreak descriptions follow the relevant linked species, including staged encounter changes; a search match does not detach a shared table from its other consumers.

Encounter data is stored in members of `bin/archive/field/resident_release.gfpak`. A table may serve several spawners or events. Inspect its related records before changing a shared slot.

The editor clones supported shared default structures before changing a record, preventing a field edit from accidentally changing a sibling's shared storage. Compatible encounter, event, and weather edits combine into one archive write. Unchanged compressed members and opaque archive data are retained.

Updated member payloads are appended. Repeated edits can therefore increase the archive size; the supported archive is bounded to 64 MiB. The writer does not silently discard unknown archive data to recover space.

## Protected Scope

Table identities, slot order, progression conditions, Alpha profile flags, and resource links remain fixed. Special species/forms, story roles, move overrides, and unsupported spawners remain protected. Tables, slots, and spawners cannot be added, removed, or reordered.

Outbreak and distortion consumers have dedicated [Outbreaks](Legends-Arceus-Outbreaks) and [Space Time Distortions](Legends-Arceus-Space-Time-Distortions) pages. When they share an editable encounter field, the same field has one pending value, not separate conflicting copies.
