# Legends Z-A Wild Encounters Editor

Wild Encounters starts from spawner ownership, then groups existing Pokemon slots into readable locations and event contexts. Tabs inside each group identify the pool, point, phase, floor, rank, mission, chapter, or other source bucket that owns the row.

A Pokemon entry shared by several spawners appears once. Its linked placements remain selectable so you can inspect the probability, conditions, source, and map role for each exact use. Saving the shared Pokemon row updates every linked placement that points to it.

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

## What You Can Edit

* species;
* form;
* minimum level;
* maximum level;
* shared Alpha chance when the source uses a supported ordinary value;
* shared Alpha level bonus when the linked Alpha reference is safe to edit.

Species choices come from Pokemon marked present in Z-A Pokemon Data. The editor shows the resulting Alpha level range as the base range plus the shared level bonus. Ordinary Alpha chances can be set from 0 through 99 percent. Existing guaranteed values, structural Alpha references, mixed sources, and unsupported custom values remain read only. Invalid base or Alpha level ranges are rejected.

Spawner probability or weight, time, weather, and other placement-specific conditions remain inspection values. Each linked placement rolls the shared Alpha chance independently. Adding and removing slots is not supported.

Numbered Wild Zone spawners use the same **Spawner N** order here and in Placement. **Map silhouette** reports whether the slot contributes to the Wild Zone completion silhouette. Slots with individual map markers are excluded, and duplicate spawners or alternate forms share one species silhouette. A mixed result remains visible when linked placements have different roles.

Alpha backed rows referenced by wild spawners stay here rather than being duplicated in Static Encounters. If a spawner reference cannot be resolved to a loaded encounter row, KM Editor reports it and does not pretend the row is safe to edit.

See also: [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]] · [[Placement Editor|Legends-Z-A-Placement-Editor]] · [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
