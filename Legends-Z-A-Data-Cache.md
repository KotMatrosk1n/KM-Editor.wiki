# Legends Z-A Data Cache

Legends Z-A Data Cache controls reusable Trinity project data for Z-A projects. It is separate from the Scarlet and Violet cache, and its maximum cache size is stored independently.

The cache is disposable read data. It never owns your clean base files, pending edits, or applied LayeredFS output.

## What It Shows

* Cache mode and maximum size controls in Settings.
* Current cache size for the Z-A cache family.
* Warmup progress after Project Setup validates a supported Z-A project.
* Diagnostics when cache warmup cannot run for the selected paths.
* Clear and refresh actions that affect cache data without touching pending edits or LayeredFS output.

## Cache Modes

| Mode | What it keeps | Best for |
| --- | --- | --- |
| Minimal | No persistent Z-A data cache. | Lowest disk use. |
| Balanced | Reusable archive metadata and warmup data. | Normal use. |
| Performance | Metadata plus reusable decompressed payloads for known editor files. | Fast repeated editor loads. |

Balanced is the default recommendation. Performance uses more disk space but can make repeated editor loads faster after warmup, especially after message tables have been discovered from the selected archive.

## Size Choices

Z-A cache size choices are:

* 128 MB
* 256 MB
* 512 MB
* 1 GB
* 2 GB

These choices are per game family. Changing the Z-A maximum cache size does not change the Scarlet and Violet maximum cache size.

## Warmup

Warmup can start after Z-A paths validate or when switching back to a Z-A project. If the cache is already fully built, KM Editor checks whether the selected project changed. If nothing changed, it reuses the cache. If output or source data changed, it rebuilds only where necessary.

```mermaid
flowchart LR
    A["Validate Z-A paths"] --> B{"Cache complete?"}
    B -->|No| C["Build cache"]
    B -->|Yes| D{"Project data changed?"}
    D -->|No| E["Reuse cache"]
    D -->|Yes| F["Rebuild needed data"]
    C --> G["Editors reuse warmed data"]
    F --> G
    E --> G
```

## Clearing Cache

Clear Cache removes Z-A cache content for the active cache family and refreshes the displayed size. Validate Paths can rebuild the cache after clearing when the selected Z-A project is valid and the active cache mode allows warmup.

## Mode Changes

Changing cache mode invalidates cache content that no longer matches the selected mode. Minimal avoids persistent warmed payloads. Balanced and Performance rebuild what they need when paths validate or when the game is selected again.

## What Gets Warmed

Z-A warmup focuses on editor data, text lookup data, discovered message tables, Wild Encounter zone and spawner mapping data, and Trinity file metadata used by supported Z-A workflows. It is not a full game archive copy.

Warmed data can include:

* Pokemon data.
* Move data.
* Item data.
* Trainer data.
* Wild encounter data.
* Static encounter data.
* Gift Pokemon data.
* Trade Pokemon data.
* Shop data.
* Placement data.
* Type Chart data.
* Text used for labels.
* Discovered message tables for supported Z-A text languages.

The visible warmup total is based on files that exist in the selected project archive. If a language or message pack is not present, it is not counted as missing work.

## Notes

If the cache cannot warm a file, the project can still remain usable. The affected editor may load more slowly or show diagnostics, but unrelated editors should not be blocked.
