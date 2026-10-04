# Legends Z-A Data Cache

Legends Z-A cache controls are on [[Settings]]. Use that page to choose a cache mode, inspect its current state, change its size limit, refresh it, or clear it safely.

## What The Cache Does

The cache keeps reusable data derived from clean base sources so editors can reopen large Z-A workflows faster. Layered Output Root data is still resolved from the active project when a workflow loads; it is not treated as permanent base cache content.

Clearing the cache removes rebuildable data. It does not remove output files, cancel pending Changes, or discard an editor draft. For example, if an editor still shows data from an older Output Root, select the intended root and validate paths again before assuming the cache is responsible.

## Cache Modes

| Mode | Persistent content | Tradeoff |
| --- | --- | --- |
| Minimal | No persistent Z-A warmup. | Lowest disk use; more work is repeated when editors load. |
| Balanced | Archive index, discovered paths, and reusable metadata. | Recommended for normal use. |
| Performance | Balanced metadata plus reusable decoded payloads for known editor files. | Faster repeated loads at the cost of more disk space. |

Changing modes clears cache content whose shape belongs to the previous mode. It does not change the project or its output.

## Size Limit

The available Z-A limits are 128 MB, 256 MB, 512 MB, 1 GB, and 2 GB. The default is 512 MB. This setting belongs to the Z-A cache family; changing it does not change another game's cache limit.

The size is a maximum for disposable cache content, not a reservation. Performance mode can grow as new editor payloads are warmed. When the limit is reached, cache entries can be pruned and loaded again later from the clean project sources.

## Warmup Flow

Warmup begins in bounded background steps after a supported Z-A project validates. Editor work and output take priority; warmup does not need to finish before every unrelated editor can open.

```mermaid
flowchart LR
    A["Validate Z-A project"] --> B{"Minimal mode?"}
    B -->|Yes| C["Use transient reads only"]
    B -->|No| D{"Matching project cache exists?"}
    D -->|Yes| E["Reuse completed entries"]
    D -->|No| F["Build archive metadata"]
    E --> G["Warm missing known paths"]
    F --> G
    G --> H["Editors reuse available cache data"]
```

The persistent cache identity includes the selected game, clean archive sources, parser state, and available data-support state. Changing those inputs selects or rebuilds the matching reusable base cache. Output Root is deliberately outside that identity: after the Output Root changes, validating again reloads the live layered project while the compatible clean-base cache can still be reused.

## What Gets Warmed

Known warmup families include Pokemon personal and Alpha Move data, runtime Moves and Boss selectors, Items and evolution-item mappings, Trainers, Gift and Trade Pokemon, Wild Encounters and spawners, Placement transforms, Shops, label text, and discovered message tables. Performance mode can retain decoded payloads for these known paths; Balanced retains their metadata.

The complete Z-A message target includes 427 DAT/TBL pairs in each of 11 languages: 4,697 logical pairs and 9,394 message files. Together with 27 distinct core workflow files, the exact de-duplicated warmup inventory is 9,421 paths. One project cache covers all languages, so changing Z-A Text's selected language does not create a separate cache identity.

This is not a full archive copy. The visible total is derived from supported paths that exist in the selected project, including available language tables. A missing optional language pack is not counted as unfinished work.

## Progress And Existing Cache

Before path validation, Project Setup shows Not checked and Awaiting path validation. Once validated, an existing cache can become Ready after one status request. The initial existing entry check returns its completed count together rather than displaying a step for every entry. Within the session, unchanged source and plan identities can reuse that result.

Performance cache checks include matching source metadata, payload existence and payload size. This is not a full content integrity scan of every cached byte. A configured cache limit can finish preparation with a bounded working set; the status message then explains that uncached files load on demand.

## Reopening A Prepared Project

Reopening reuses matching completed progress and retained payloads instead of restarting the entire warmup inventory. The first check still verifies the source and plan identity plus the required cached files. Missing, changed or incompatible entries are rebuilt; a Ready label is not permission to reuse stale data. Performance mode can retain a bounded working set when the complete inventory exceeds the configured limit.

For example, applying a loose move table keeps that file in the live output layer while compatible base cache entries remain reusable. Changing the underlying base archive invalidates the affected reusable state. Clear Cache remains a deliberate rebuild operation, not a prerequisite for every launch.

## Brief File Locks

Cache metadata is published by replacing a complete file. Brief Windows sharing or access failures receive bounded retries, keeping the previous complete file available until replacement succeeds. Persistent permission or storage failures still produce diagnostics. Correct the reported access problem and refresh; repeated cache deletion is not required for an ordinary transient lock.

## Clear, Refresh, And Troubleshooting

**Clear Cache** removes Z-A cache metadata and payloads, refreshes the displayed size, and leaves pending work and the Output Root alone. Validate paths again to rebuild warmup data when Balanced or Performance mode is active.

If warmup cannot read one optional entry, the affected workflow may load on demand or report its own diagnostic while unrelated workflows remain usable. If the editor is slow, Balanced is the best first baseline; use Performance when repeated loads justify the extra disk use.

[[Settings]] is the authoritative page for current modes, limits, and cleanup behavior.
