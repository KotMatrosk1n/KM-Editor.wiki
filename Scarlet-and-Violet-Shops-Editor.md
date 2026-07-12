# Scarlet And Violet Shops Editor

The Shops Editor covers friendly shop lineups and TM Machine recipes. These sources have different capabilities, so controls change with the selected row.

## Shop Lineups

For supported shop inventories, KM Editor can:

* Change an item in an existing slot.
* Add or remove inventory entries.
* Replace the ordered inventory list.
* Edit sort order and mapped unlock conditions.
* Edit condition values and badge requirements where supported.

Inventory order matters. The preview and pending change summary show the resulting list before output.

Known unlock conditions use readable constrained choices. Unknown conditions remain visible as raw values rather than being forced into a misleading label.

## TM Machine Recipes

TM Machine rows can expose:

* Move.
* LP cost.
* Up to three material items and counts.
* Development number and region values where mapped.

TM Machine inventory order is fixed by its source. Add, remove, and whole list replacement controls are not offered for those rows.

## Shared Data And Output

Source and layer labels identify the selected lineup or regional recipe table. A change to shared unlock or recipe data can affect more than one visible location, so review its key and source before saving.

Saving stages shop changes in [[Changes and Apply]]. The output plan preserves unrelated rows and lists every file that will be written. Existing loose output takes precedence over Base RomFS data when it supplies the same virtual path.
