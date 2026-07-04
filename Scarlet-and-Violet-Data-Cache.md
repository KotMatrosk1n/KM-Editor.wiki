# Scarlet And Violet Data Cache

Scarlet and Violet Data Cache controls how much reusable project data KM Editor keeps between editor loads. It is only visible when the selected project is Pokemon Scarlet or Pokemon Violet.

The cache is for Scarlet and Violet data workflows. Sword and Shield editors keep using their existing load paths. Legends Z-A has a separate [[Z-A Data Cache|Legends-Z-A-Data-Cache]] with its own size setting and cache files.

The short version: Scarlet and Violet data lives behind large Trinity archives. Without a persistent cache, repeated editing can spend a lot of time reopening the same archive metadata and decompressing the same files. The cache moves that repeated work into warmup and reuses the results when you open or reopen supported editors.

## What It Shows

* Cache mode and maximum size controls in Settings.
* Current cache size for the Scarlet and Violet cache family.
* Warmup progress when Project Setup is validating a supported project.
* Diagnostics when cache warmup cannot run for the selected paths.
* Clear and refresh actions that affect cache data without touching pending edits or LayeredFS output.

## Cache Modes

| Mode | What it keeps | Best for |
| --- | --- | --- |
| Minimal | No persistent Scarlet and Violet data cache. | Lowest disk use. |
| Balanced | Reusable archive metadata and warmup data. | Normal use. |
| Performance | Metadata plus reusable decompressed payloads for known editor files. | Fast repeated editor loads. |

Balanced is the recommended mode for most users. Performance uses more disk space but can make repeated editor loads feel much quicker.

## How It Works

```mermaid
flowchart LR
    A["Validated Scarlet or Violet project"] --> B["Build project fingerprint"]
    B --> C["Build or reuse Trinity index"]
    C --> D["Warm supported editor files"]
    D --> E["Editors read cached metadata or payloads"]
    E --> F["Changed files still write through Changes"]
```

KM Editor builds a cache project from the selected game and the source archive state. If the selected game or source archive changes, the cache key changes too, so stale data is not reused for a different project.

The cache has three practical pieces:

* Trinity index: reusable archive lookup data so KM Editor does not have to rebuild the archive map on every supported editor load.
* Virtual file entries: per file metadata for the editor data KM Editor warms.
* Decompressed payloads: Performance mode only. These are the already read and decompressed bytes for known editor files.

Cache files are disposable. If cache metadata is missing, corrupt, out of date, or from another source archive, KM Editor rebuilds it from the validated project.

## Warmed Data

Warmup focuses on the Scarlet and Violet files that normal editors repeatedly need. The warmed set includes:

* Pokemon personal data.
* Move data.
* Item data.
* Trainer data.
* Wild encounter data.
* Static encounter and placement related data.
* Tera raid and reward table data.
* Shop and TM Machine data.
* Gift Pokemon data.
* Trade Pokemon data.
* Hidden item and rummaging item data.
* English lookup text used for names, places, abilities, trainers, trainer classes, moves, items, and Pokemon labels.

That list is intentionally editor focused. KM Editor does not cache every file in the game just because it exists.

## Warmup

When Scarlet or Violet paths validate and the project has the required data support, KM Editor starts cache warmup from Project Setup. If the cache is already complete, KM Editor checks whether project data changed before rebuilding.

```mermaid
flowchart LR
    A["Validate Scarlet or Violet paths"] --> B["Warm cache"]
    B --> C["Progress percent"]
    C --> D["Editors reuse cache"]
```

The progress bar shows the warmup percentage. If warmup cannot run, KM Editor keeps the project usable and reports the reason instead of blocking unrelated editors.

Warmup runs as a series of small steps. That is why the UI can show a real percentage instead of a vague busy spinner.

## Performance Effect

Cold Scarlet and Violet editor loads can be expensive because each load may need to:

* Open the Trinity archive pair.
* Build or read archive lookup metadata.
* Locate one or more virtual files.
* Decompress the same payloads used by the editor.
* Rebuild the editor view from those files.

That cost is most noticeable during repeated editing. For example, a small batch such as removing shiny locks from Trade Pokemon may only change a few dozen rows, but the old cold path could still feel like a full archive read every time the editor loaded, refreshed, reviewed, or applied. On normal storage that can mean waiting tens of seconds, and on slower storage or larger project states it can feel closer to a minute or more.

With Balanced mode, KM Editor avoids rebuilding the Trinity lookup work for the same validated project. With Performance mode, KM Editor can also reuse known decompressed payloads, so repeated editor loads after warmup are usually closer to a few seconds instead of paying the full cold archive cost again.

This is not a promise that every apply will be instant. KM Editor still validates edits, rebuilds changed output, writes LayeredFS files, and patches descriptors when needed. The cache removes repeated read and decompression work. It does not skip correctness checks.

## Safety And Invalidation

The cache is keyed by the selected game and source archive state. It also tracks cache schema and reader versions. If any of those no longer match, KM Editor treats the old cache as disposable and rebuilds.

Changing cache mode invalidates cache content that no longer matches the selected mode. It does not change pending edits, output format, or the selected game's data.

The cache does not own your LayeredFS output. Clearing it removes reusable read data, not applied mod files.

## Settings Controls

Settings shows the Scarlet and Violet Data Cache section only for Scarlet and Violet projects.

Controls include:

* Cache mode.
* Maximum cache size.
* Current cache size.
* Refresh Cache Size.
* Clear Cache.

Maximum cache size choices are:

* 128 MB
* 256 MB
* 512 MB
* 1 GB
* 2 GB

Clear Cache asks for confirmation first, removes active cache content, and refreshes the displayed size. Refresh Cache Size updates the displayed value, including when the number did not change.

When the cache exceeds the maximum size, KM Editor prunes older cached project data first and keeps the active project protected during the current session. Scarlet and Violet and Z-A maximum cache sizes are not shared.

## When To Use This

* Faster repeated Scarlet and Violet editor loads.
* Keeping cache size visible from Settings.
* Switching between conservative disk use and performance without changing editor behavior.
* Reopening S/V editors repeatedly while making several related changes.
* Avoiding repeated archive setup while reviewing and applying normal S/V editor changes.

## Notes

Minimal mode is useful when disk space matters more than repeated load speed. Balanced is the default recommendation. Performance is best when you are actively working across several Scarlet and Violet editors and want the fastest repeated loads.
