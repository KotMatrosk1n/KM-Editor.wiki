# Scarlet And Violet Placement Editor

The Placement Editor separates item related world data into three categories. Fixed Pokemon and coin symbols belong in the [[Static Encounters Editor|Scarlet-and-Violet-Static-Encounters-Editor]].

## Visible Items

Visible Items come from world scene data. KM Editor can change the item ID and quantity when the selected point exposes the supported numeric fields. The scene writer updates only those two properties and preserves the surrounding scene structure.

The following scene values are shown for identification but remain read only:

* Position and rotation.
* Point name and point type.
* Scene links, keys, and other related scene properties.

Coordinates are intentionally not editable. They are not proven safe for general scene writeback, and changing an unrelated number in a scene file is not an acceptable substitute for a mapped coordinate editor.

## Hidden Items

Hidden Item rows are item pool tables, not scene coordinates. Each mapped pool can expose up to ten slots with:

* Item.
* Emerge value.
* Drop count.

Paldea, Kitakami, Blueberry, and Link Club sources remain separately labeled where present. Editing a pool changes every hidden item point that uses that table row.

## Rummaging Points

Rummaging Points expose their category, pattern, and up to five item choices. These are pool rules for rummaging behavior, not movable world objects.

## Save Behavior

Saving stages only mapped fields in [[Changes and Apply]]. Visible item output preserves scene coordinates and unrelated properties. Hidden and rummaging output rebuilds the mapped table while retaining untouched rows.

Check source and layer labels before editing. Existing loose output can supply the selected row, and a shared pool may affect more locations than its display name alone suggests.

## What This Editor Does Not Do

* It does not move world objects.
* It does not add or remove scene points.
* It does not edit fixed or coin symbol Pokemon.
* It does not turn hidden item pools into true coordinate based placements.
