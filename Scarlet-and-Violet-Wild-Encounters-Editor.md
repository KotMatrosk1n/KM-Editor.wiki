# Scarlet And Violet Wild Encounters Editor

The Wild Encounters Editor changes existing encounter slots from:

`world/data/encount/pokedata/pokedata/pokedata_array.bin`

Scarlet and Violet organize these tables by conditions rather than by the encounter layout used in other game families.

## Finding The Right Slot

The location browser groups related condition rows. A condition row may include:

* Area and game availability.
* Terrain, time, and biome.
* Required flag.
* Slot count and total lot weight.

The selected game's filter hides rows that belong only to the other version while keeping shared rows available. Always read the complete condition summary before editing a similar looking slot.

## Editable Slot Values

For each existing slot, KM Editor can change:

* Species.
* Form.
* Lot weight.
* Minimum level.
* Maximum level.

Resolved form labels and sprites help identify supported forms, while raw IDs remain visible for unusual or custom values.

## Lot Weight Is Relative

Lot values are weights within the selected condition group. They do not need to total `100`. Increasing one slot changes its share relative to the other slots in that same group.

Some exact condition groups contain a single slot. That can be valid data, so use the condition row browser to compare nearby area, terrain, time, biome, flag, or version combinations before assuming rows are missing.

## Boundaries And Output

The editor changes mapped values on existing rows. It does not add or remove encounter slots. Saving stages changes in [[Changes and Apply]] and preserves conditions and unknown data that were not edited.

Use [[Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]] for scripted fixed Pokemon and [[Placement|Scarlet-and-Violet-Placement-Editor]] for item placement tables.
