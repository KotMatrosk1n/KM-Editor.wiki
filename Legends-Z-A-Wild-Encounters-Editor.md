# Wild Encounters Editor

This Legends Z-A page covers wild encounter Pokemon rows loaded through Z-A spawner and encounter data.

Z-A wild encounters are not organized like Sword and Shield weather tables or Scarlet and Violet condition rows. The editor groups mapped spawners into Wild Zones, then shows the spawners and slots KM Editor can resolve.

## What It Shows

* Wild Zone list with readable zone names where the spawner key can be mapped.
* Raw spawner labels for mapped outzone and dungeon spawners that are not part of a numbered Wild Zone.
* Spawner rows inside the selected zone.
* Slot cards with species id, species, form, level range, and probability.
* Alpha labels where the encounter data marks a slot as alpha.
* Linked encounter data when the referenced row can be resolved.
* Diagnostics for unresolved encounter references.

```mermaid
flowchart LR
    A["Wild Zone"] --> B["Spawners"]
    B --> C["Encounter slots"]
    C --> D["Encounter data row"]
    D --> E["Species and form"]
    D --> F["Level range"]
    D --> G["Alpha state"]
```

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

## Small Spawner Groups

Some Wild Zone or raw spawner groups have only one or two spawners. KM Editor keeps those rows visible instead of merging them blindly, because separate spawners can point at different placement or source records even when they preview the same Pokemon.

## When To Use This

* Editing existing Z-A wild Pokemon slots.
* Reviewing unresolved source references.
* Checking which spawner inside a Wild Zone owns a slot.
* Checking source provenance for spawner driven encounter data.

## Notes

Unresolved encounter data means KM Editor found a reference that did not resolve to a loaded encounter row. It reports that state instead of pretending the row is safe to edit.
