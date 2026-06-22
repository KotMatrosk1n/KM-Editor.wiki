# Scarlet And Violet Data Cache

Scarlet and Violet Data Cache controls how much reusable project data KM Editor keeps between editor loads. It is only visible when the selected project is Pokemon Scarlet or Pokemon Violet.

The cache is for Scarlet and Violet data workflows. Sword and Shield editors keep using their existing load paths.

## Cache Modes

| Mode | What it keeps | Best for |
| --- | --- | --- |
| Minimal | No persistent Scarlet and Violet data cache. | Lowest disk use. |
| Balanced | Reusable archive metadata and warmup data. | Normal use. |
| Performance | Metadata plus reusable decompressed payloads for known editor files. | Fast repeated editor loads. |

Balanced is the recommended mode for most users. Performance uses more disk space but can make repeated editor loads feel much quicker.

## Warmup

When Scarlet or Violet paths validate and the project has the required data support, KM Editor starts cache warmup from Project Setup.

```mermaid
flowchart LR
    A["Validate Scarlet or Violet paths"] --> B["Warm cache"]
    B --> C["Progress percent"]
    C --> D["Editors reuse cache"]
```

The progress bar shows the warmup percentage. If warmup cannot run, KM Editor keeps the project usable and reports the reason instead of blocking unrelated editors.

## Settings Controls

Settings shows the Scarlet and Violet Data Cache section only for Scarlet and Violet projects.

Controls include:

* Cache mode.
* Maximum cache size.
* Current cache size.
* Refresh Cache Size.
* Clear Cache.

Maximum cache size choices are:

* 1 GB
* 5 GB
* 10 GB
* 25 GB
* 50 GB

Clear Cache asks for confirmation first. Refresh Cache Size updates the displayed value, including when the number did not change.

## Good For

* Faster repeated Scarlet and Violet editor loads.
* Keeping cache size visible from Settings.
* Switching between conservative disk use and performance without changing editor behavior.

## Notes

Changing cache mode affects future loads. It does not change pending edits, output format, or the selected game's data.
