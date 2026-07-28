# Legends Z-A Wild Encounters Editor

Wild Encounters starts from spawner ownership, then groups existing Pokemon slots into readable locations and event contexts. Tabs inside each group identify the pool, point, phase, floor, rank, mission, chapter, or other source bucket that owns the row.

Every selected Pokemon entry shows its placement table, including entries with only one linked placement. Each row identifies the exact spawner and slot and shows Weight, time, weather, phase conditions, Alpha chance, and map role when available. Staging shared Pokemon fields updates every linked placement that points to the entry. Weight and Slot Max Count remain specific to the selected placement, while Overall Min Count and Overall Max Count belong to its spawner.

## Organization

Supported context includes:

* numbered Wild Zones;
* districts, sectors, spawn groups, spawn points, special encounters, and alpha sources outside Wild Zones;
* rooftops;
* Dimension Wild type pools and ranks;
* Dimension and normal dungeons;
* boss battles and their phases, rematches, simulations, or rush variants;
* side missions, story chapters, and other events.

Raw source context remains visible when a safer public label is not available. A broad label means the row is known but its exact friendly name is unresolved.

## Phase Conditions

Phase conditions are read only. The selected encounter details and the table's Conditions cell show the interpreted rule. Known operator codes mean: 1 exactly, 2 anything except, 3 after, 4 before, 5 at or after, 6 at or before, and 8 inclusive range. Unknown operators retain their raw code and values. Hover the Spawner cell to see only the stored phase numbers.

## What You Can Edit

* species;
* form;
* minimum level;
* maximum level;
* raw slot Weight;
* Slot Max Count;
* spawner Overall Min Count;
* spawner Overall Max Count;
* shared Alpha chance when the source uses a supported ordinary value;
* shared Alpha level bonus when the linked Alpha reference is safe to edit.

Species choices come from Pokemon marked present in Z-A Pokemon Data. The editor shows the resulting Alpha level range as the base range plus the shared level bonus. Ordinary Alpha chances can be set from 0 through 99 percent. Existing guaranteed values, structural Alpha references, mixed sources, and unsupported custom values remain read only. Invalid base, Alpha, or overall count ranges are rejected.

Weight is a raw relative selection value and does not need to total 100. Its listed share is not a guaranteed spawn probability because time, weather, quest eligibility, and count caps can still change the result. Slot Max Count limits the selected slot. Overall Min Count and Overall Max Count control the selected spawner's total population and update all of its mapped appearance objects together.

When a stored Weight, Slot Max Count, or appearance count is omitted as a default, the field remains read only rather than being rebuilt unsafely. Time, weather, phase, and other placement-specific conditions remain inspection values. Each linked placement rolls the shared Alpha chance independently. Adding and removing slots is not supported.

**Apply to Entire Zone** stages the selected row's minimum and maximum levels for every editable encounter row in the current zone. Shared rows are updated once, and unrelated drafts remain staged.

## Revert A Selected Encounter To Vanilla

Choose **Revert to Vanilla** below Edit to stage the verified base values for the selected encounter. This restores species, form, minimum and maximum level, Alpha chance, Alpha level bonus, the selected slot's Weight and Slot Max Count, and the selected spawner's Overall Min Count and Overall Max Count.

Shared encounter-row values return to vanilla for every linked placement that uses that row. Weight and Slot Max Count remain limited to the selected slot. Overall Min Count and Overall Max Count return to vanilla for the owning spawner without changing sibling slot values.

The action uses the normal Review and Apply workflow and never writes output directly. A local draft on the selected encounter must be staged or discarded first. Unrelated pending edits and drafts remain in place, and selecting an encounter that is already vanilla clears only its matching pending values.

Numbered Wild Zone spawners use the same **Spawner N** order here and in Placement. **Map silhouette** reports whether the slot contributes to the Wild Zone completion silhouette. Slots with individual map markers are excluded, and duplicate spawners or alternate forms share one species silhouette. A mixed result remains visible when linked placements have different roles.

Alpha backed rows referenced by wild spawners stay in Wild Encounters. If a spawner reference cannot be resolved to a loaded encounter row, KM Editor reports it and does not pretend the row is safe to edit.

See also: [[Changes and Apply]] · [[Placement Editor|Legends-Z-A-Placement-Editor]] · [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
