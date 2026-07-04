# Wild Encounters Editor

This Scarlet and Violet page covers wild encounter tables, slot Pokemon, forms, lot weight, and level ranges.

Scarlet and Violet encounters are not shaped like Sword and Shield encounters. This page is separate from [[Wild Encounters Editor]] because Scarlet and Violet tables depend on area, terrain, time, biome, version, and other table dimensions instead of the Sword and Shield Symbol, Hidden, and weather layout.

## What It Shows

* Encounter table list with location, game availability, and area summary.
* Selected table details and source provenance.
* Scarlet only, Violet only, and shared table filtering based on the selected game.
* S/V condition rows for the selected location, with area, game, terrain, time, biome, flag, slot count, and total lot weight.
* Slot cards with form-aware sprites, species ID, species name, form label, level range, and lot weight.
* Slot condition details such as band group and voice class when those values are present.

```mermaid
flowchart LR
    A["Location"] --> B["Condition rows"]
    B --> C["Area"]
    B --> D["Terrain, time, biome, flag"]
    B --> E["Version"]
    B --> F["Slots"]
    F --> G["Species, form, lot weight, levels"]
```

## What You Can Edit

* Slot species.
* Slot form.
* Lot weight.
* Minimum level.
* Maximum level.

Form choices use Scarlet and Violet form metadata where KM Editor can resolve it. This includes known special cases such as Lycanroc forms and seasonal Deerling or Sawsbuck forms, so the sprite and visible form label should match the selected slot.

## Location Browser

The table list groups rows by readable location first, then lets the selected location show its condition rows. Those condition rows carry the real area, terrain, time, biome, flag, version, and lot-weight shape instead of flattening everything into one giant slot list.

## Lot Weight

Scarlet and Violet slot values are relative lot weights inside the selected filter group. They do not have to add to exactly `100`.

KM Editor shows the total lot weight for the selected group and the approximate share for the selected slot. That keeps the raw game value visible while still giving a useful chance estimate.

## When To Use This

* Editing Scarlet and Violet wild Pokemon tables.
* Reviewing which version, area, terrain, time, and biome a table belongs to.
* Comparing adjacent condition rows without treating Sword and Shield encounter rules as truth.

## Notes

Some exact condition rows naturally have one slot. When that happens, KM Editor shows that single-slot row and keeps the condition-row browser available so you can move to nearby area, terrain, time, biome, flag, or version combinations.

Add and remove slot workflows are still future work. The current editor focuses on editing mapped values on existing rows.
