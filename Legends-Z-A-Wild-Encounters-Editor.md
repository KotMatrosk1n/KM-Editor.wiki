# Legends Z-A Wild Encounters Editor

Wild Encounters starts from spawner ownership, then groups existing Pokemon slots into readable locations and event contexts. Tabs inside each group identify the pool, point, phase, floor, rank, mission, chapter, or other source bucket that owns the row.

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
* maximum level.

Species choices come from Pokemon marked present in Z-A Pokemon Data. Probability or weight, alpha state, time, and weather are shown for inspection where available but are not editable. Adding and removing slots is also not supported.

Alpha backed rows referenced by wild spawners stay here rather than being duplicated in Static Encounters. If a spawner reference cannot be resolved to a loaded encounter row, KM Editor reports it and does not pretend the row is safe to edit.

See also: [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]] · [[Placement Editor|Legends-Z-A-Placement-Editor]] · [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
