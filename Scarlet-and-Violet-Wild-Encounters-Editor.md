# Scarlet And Violet Wild Encounters Editor

The Scarlet and Violet Wild Encounters editor covers wild encounter tables, slot Pokemon, forms, lot weight, and level ranges for Scarlet and Violet projects.

Scarlet and Violet encounters are not shaped like Sword and Shield encounters. This page is separate from [[Wild Encounters Editor]] because Scarlet and Violet tables depend on area, terrain, time, biome, version, and other table dimensions instead of the Sword and Shield Symbol, Hidden, and weather layout.

## What It Shows

* Encounter table list with location, game availability, and area summary.
* Selected table details and source provenance.
* Scarlet only, Violet only, and shared table filtering based on the selected game.
* Facet selectors for area, version, terrain, time, biome, and flags where the table has those dimensions.
* Slot cards with species ID, species name, level range, and lot weight.
* Slot condition details such as band group and voice class when those values are present.

```mermaid
flowchart LR
    A["Encounter table"] --> B["Area"]
    A --> C["Terrain"]
    A --> D["Time"]
    A --> E["Biome"]
    A --> F["Slots"]
    F --> G["Species, form, lot weight, levels"]
```

## What You Can Edit

* Slot species.
* Slot form.
* Lot weight.
* Minimum level.
* Maximum level.

## Lot Weight

Scarlet and Violet slot values are relative lot weights inside the selected filter group. They do not have to add to exactly `100`.

KM Editor shows the total lot weight for the selected group and the approximate share for the selected slot. That keeps the raw game value visible while still giving a useful chance estimate.

## Good For

* Editing Scarlet and Violet wild Pokemon tables.
* Reviewing which version, area, terrain, time, and biome a table belongs to.
* Comparing adjacent encounter filters without treating Sword and Shield encounter rules as truth.

## Notes

Some exact filter combinations naturally have one matching row. When that happens, KM Editor shows the one row result and keeps the facet controls available so you can move to nearby filters.

Add and remove slot workflows are still future work. The current editor focuses on editing mapped values on existing rows.

