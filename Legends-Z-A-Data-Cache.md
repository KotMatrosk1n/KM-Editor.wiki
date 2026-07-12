# Legends Z-A Data Cache

The Z-A cache makes repeated editor loads faster. It stores disposable copies of base project data only. It never owns your source files, Output Root, pending changes, or generated output.

## Cache Modes

| Mode | What it keeps | Best fit |
| --- | --- | --- |
| Minimal | No persistent index, metadata, or editor payloads | Lowest disk use |
| Balanced | Reusable base file indexes and metadata | Recommended for most projects |
| Performance | Balanced data plus selected decompressed editor payloads | More reusable data for repeated editor work |

The size limit can be set to 128 MB, 256 MB, 512 MB, 1 GB, or 2 GB. Z-A has its own setting, separate from other game families.

Performance mode respects the selected limit. If a complete payload will not fit, KM Editor loads it on demand instead of exceeding the limit. A larger limit can keep more editors ready, but it does not change the data they read.

## Responsiveness And Eviction

Warmup runs in the background and yields to active editor work. Desktop retention keeps the active workflow, dirty drafts, and workflows with pending changes in memory. Older clean workflow data may be released and loaded again later.

This means the reported cache size can grow as you open different editors, but it remains bounded by the configured limit. Growth within that limit is expected; repeated unbounded growth is not.

## Clearing The Cache

Use **Settings > Clear Cache** to remove disposable Z-A cache data. This does not delete source data, Output Root files, or pending changes. A valid project rebuilds only what it needs.

Clear the cache when:

* editor data remains stale after paths validate;
* a base archive was replaced outside KM Editor;
* cache diagnostics report an incomplete or unreadable entry;
* disk use does not settle within the selected limit.

The Output Root is read live and is not part of the persistent base data cache. Changing it and selecting **Validate Paths** reloads affected workflows from the new root.

See also: [[Z-A Overview|Legends-Z-A-Overview]] · [[Project Setup]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
