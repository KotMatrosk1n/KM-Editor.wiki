# Wild Encounters Editor

This Legends Z-A page covers wild Pokemon rows loaded through Z-A spawner and encounter data.

Z-A wild encounters are not organized like Sword and Shield weather tables or Scarlet and Violet condition rows. The editor starts from spawner ownership, then groups the rows into readable buckets so users are not stuck reading raw `id_zdm_random` or internal boss keys all day. Nobody signed up for that.

## What It Shows

* Wild Zone groups with readable zone names where the spawner key can be mapped.
* Outside Wild Zone groups by district, sector, spawn group, spawn point, special encounter, alpha, or other spawner context.
* Rooftop groups together, with district and roof number when KM Editor can resolve the roof.
* Dimension Wild Pool groups by type pool and rank.
* Dimension Dungeon, normal dungeon, boss battle, side mission, story event, and other event groups.
* Spawner tabs inside the selected group for pools, ranks, phases, floors, missions, chapters, or internal spawn buckets.
* Slot cards with species ID, species, form, level range, probability, and alpha state.
* Linked encounter data when the referenced row can be resolved.
* Source provenance for the selected zone, spawner, and encounter slot.

```mermaid
flowchart LR
    A["Readable group"] --> B["Spawner tabs"]
    B --> C["Spawner rows"]
    C --> D["Encounter slots"]
    D --> E["Species and form"]
    D --> F["Levels and probability"]
    D --> G["Alpha state"]
```

## Organization

| Group | What it means |
| --- | --- |
| Wild Zones | Numbered Lumiose Wild Zone spawners. |
| Outside Wild Zones | District and sector spawners outside numbered Wild Zones. |
| Rooftops | Roof spawners, grouped together and labeled with district plus roof number when known. |
| Dimension Wild Pools | Random Dimension Wild pools grouped by Pokemon type pool and rank. |
| Dimension Dungeons | Dimension dungeon spawner pools and floor or area buckets. |
| Dungeons | Normal dungeon encounter groups. |
| Boss Battles | Boss encounter spawners, grouped by boss and variant such as main battle, phase, rematch, simulation, or rush. |
| Side Mission Events | Side mission encounter groups. |
| Story Chapter Events | Story chapter encounter groups. |
| Other Events | Event spawners that do not fit one of the cleaner buckets yet. |

The visible label is meant for editing. The raw spawner key still stays available through source and provenance fields when you need to trace the original file.

## What You Can Edit

* Slot species.
* Slot form.
* Minimum level.
* Maximum level.

Species choices are filtered to Pokemon marked present in Z-A Pokemon Data.

## Probability

Probability is shown for review. Current editing focuses on the mapped Pokemon and level fields for existing rows.

## Alpha Slots

Alpha is shown as encounter metadata when KM Editor can resolve it from the linked encounter data. It is a property of the resolved encounter row, not just a visual label on the card.

Alpha-backed wild rows belong to Wild Encounters. They are not duplicated into [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]] just because the underlying encounter data can look fixed.

## Unresolved Or Raw-Looking Rows

If a row still shows a broad event label or raw source detail, it means KM Editor does not have a safer public label for that exact source yet. The editor keeps the row visible instead of hiding it, because an awkward label is still better than a missing encounter.

## When To Use This

* Editing existing Z-A wild Pokemon slots.
* Browsing Wild Zones, rooftops, outside Wild Zone spawners, bosses, dungeons, and Dimension Wild pools without reading raw data keys.
* Checking which spawner inside a grouped location owns a slot.
* Reviewing alpha state and unresolved source references.

## Notes

Unresolved encounter data means KM Editor found a reference that did not resolve to a loaded encounter row. It reports that state instead of pretending the row is safe to edit.

Add and remove slot workflows are still future work. The current editor focuses on editing mapped values on existing rows.
