# Legends Arceus Data Cache

PLA's Data Cache reuses verified source catalogs so supported editors do less repeated work. It is disposable application data, not a backup of a mod or an alternative Output Root.

## Choose A Mode

Open **Settings > Data Cache** with PLA selected. The default limit is 512 MB, configurable from 128 MB through 2 GB.

| Mode | Reused data |
| --- | --- |
| Minimal | Bounded memory reuse without persistent project catalogs |
| Balanced | Core Base table catalogs persisted to disk |
| Performance | Balanced data plus supported archive editor catalogs |

Balanced background preparation covers Pokemon, Moves, Text, Items, and Trainers. Performance also prepares supported encounter, outbreak, and weather catalogs when compression support is available. Optional preparation yields to foreground work.

## Source Identity

Cache entries bind the selected source paths, executable identity, game text language, compression support, and actual input content. File contents and catalog membership are checked, including replacements that preserve size and modification time.

Only verified Base catalogs persist between launches. Output derived views remain in memory, and pending sessions build their current composed state. A cache hit never replaces the source checks used by Stage, Review, or Apply.

For example, changing a Text label in output does not require copying that edited message into a persistent Base cache. The effective editor still reads the current output and pending text.

## Clear And Recover

Use Clear Cache to remove reusable artifacts. This preserves unsaved editor drafts and pending changes; it does not delete Base or Output Root files. Missing or corrupt artifacts are rebuilt from current valid sources.

Completed preparation survives ordinary memory eviction and restart. Explicit clearing or a relevant source change invalidates it. Cache size reflects measured storage, and pruning respects the selected limit.

Project data cache and Analysis Tools are separate. Analysis Tools are unavailable for PLA, and Project Setup and analysis settings explain that limitation without starting unsupported preparation. This does not disable editor caching, its three modes, or its size controls.

Related: [Settings](Settings), [Project Setup](Project-Setup), and [PLA Troubleshooting](Legends-Arceus-Troubleshooting).
