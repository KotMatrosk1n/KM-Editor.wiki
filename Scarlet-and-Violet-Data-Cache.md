# Scarlet And Violet Data Cache

Scarlet and Violet Data Cache controls how much reusable clean-project data KM Editor keeps between editor loads. Its controls live on [[Settings]], but this page explains what the modes retain and why cache state is separate from layered output.

The short version is that the cache accelerates Base RomFS archive lookup and decompression. Existing loose files in the Output Root remain a live project layer and are not stored as persistent cache inputs. If you are trying to determine why an editor shows a particular record, check its source and layer label before clearing the cache.

## Cache Modes

| Mode | Persistent data | Tradeoff |
| --- | --- | --- |
| **Minimal** | No persistent Scarlet and Violet archive cache | Lowest storage use; repeated opens can repeat more archive work |
| **Balanced** | Descriptor and filesystem index data plus warmup metadata | Recommended balance for normal editing |
| **Performance** | Balanced data plus decompressed payloads for known editor files | Faster repeated editor loads with more storage use |

The maximum size is a limit, not a preallocated file. Performance mode retains a bounded working set when every reusable payload cannot fit, and evicted files remain readable on demand.

## What Is Keyed And What Is Live

```mermaid
flowchart LR
    A["Selected game"] --> D["Reusable base cache key"]
    B["Base archive descriptor and filesystem stamps"] --> D
    C["Parser and available data-support state"] --> D
    D --> E["Index and optional decompressed payloads"]
    F["Output Root loose files"] --> G["Live layered source resolution"]
    E --> H["Open editor"]
    G --> H
```

The reusable key follows the selected game and clean archive state. A different archive, changed parser state, or changed available data support produces a different reusable state instead of borrowing entries blindly.

Output Root is intentionally outside that key. Suppose a move table is cached from the clean archive and you later apply a loose move table. The next load resolves the loose output layer first; it does not return the clean cached payload as if the layered file did not exist.

## Warmup And Reuse

Warmup focuses on paths used repeatedly by normal editors: Pokemon, moves, items, trainers, encounters, raids and rewards, shops, gifts, trades, placement-related tables, and lookup text. It does not try to cache every archived file.

Warmup resumes completed paths, works in small bounded batches, and yields to foreground editor loads. Minimal mode skips persistent warmup. Balanced warms reusable archive lookup state, while Performance may also retain decoded payload bytes.

Cache files are disposable. Missing, stale, unreadable, or incompatible cache state is rebuilt from the current validated base project. Pending changes and generated output are separate data and are not deleted by **Clear Cache**.

## Progress And Existing Cache

Before path validation, Project Setup shows Not checked and Awaiting path validation. Once validated, an existing cache can become Ready after one status request. The initial existing entry check returns its completed count together rather than displaying a step for every entry. Within the session, unchanged source and plan identities can reuse that result.

Performance cache checks include matching source metadata, payload existence and payload size. This is not a full content integrity scan of every cached byte. A configured cache limit can finish preparation with a bounded working set; the status message then explains that uncached files load on demand.

## Reopening A Prepared Project

Reopening reuses matching completed progress and retained payloads instead of restarting the entire warmup inventory. The first check still verifies the source and plan identity plus the required cached files. Missing, changed or incompatible entries are rebuilt; a Ready label is not permission to reuse stale data. Performance mode can retain a bounded working set when the complete inventory exceeds the configured limit.

For example, applying a loose move table keeps that file in the live output layer while compatible base cache entries remain reusable. Changing the underlying base archive invalidates the affected reusable state. Clear Cache remains a deliberate rebuild operation, not a prerequisite for every launch.

## Size And Cleanup

[[Settings]] shows mode, maximum size, current size, progress, refresh, and clear controls. Older reusable cache data can be evicted as the configured limit is approached. The active project remains readable even when a payload is not retained, because the source archive is still the authority.

Use **Clear Cache** after replacing a Base RomFS archive in place or when base data still proves stale. Do not use it as the first response to a value intentionally coming from the Output Root layer.
