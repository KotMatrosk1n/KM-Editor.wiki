# Legends Z-A Items Editor

Items Editor changes Z-A item records, prices, bag behavior, use effects, and machine assignments. Names and selectors use the real item IDs from the active project.

## What You Can Edit

* item type, bag pocket, sort order, stack cap, and prices;
* machine move assignment and TM number on machine item records;
* mapped use flags and effects;
* healing, stat boost, experience, friendship, and EV values;
* whether the item is an evolution item.

**Can use on Pokemon** is a read only result derived from the item's actual effects. It is not a general purpose switch. **Evolution item** is the editable control for direct use evolution behavior.

## Custom Evolution Items

Enabling **Evolution item** assigns the selected item the behavior and mapping needed to work like a direct use evolution stone. The Pokemon Editor then lists that real item ID and name for Use Item evolutions.

KM Editor protects existing behavior:

* only the selected item becomes usable through this conversion;
* unrelated items remain inert;
* an item with conflicting direct use behavior is rejected instead of overwritten;
* malformed or exhausted mapping capacity fails validation without writing output;
* disabling the flag removes direct use but keeps the reserved mapping, protecting Pokemon evolutions that may still reference it.

A clean stock project has room for up to 78 safe custom mappings. Existing output, protected rows, or earlier custom mappings can reduce the remaining capacity. The validation message is the authoritative result for the active project.

## Machine Items And Prices

Machine controls are available only on machine item records. Their labels follow the selected record's current move assignment. Selected TM details show the current move, verified base move, and number of compatible Pokemon rows when that ownership can be resolved safely. Manual price edits and accepted [[Dump Importer|Legends-Z-A-Dump-Importer]] rows use the same Changes review and output path.

Price and Sell price share one stored base value. Editing either keeps the 2 to 1 Price-to-Sell relationship synchronized.

The **TM number** control manages the visible number, stored sort number, and machine index as one assignment. The sort number matches the displayed TM number, while the machine index remains one less. Choosing a number already owned by another TM stages a reciprocal swap. It does not change either item's identity, taught move, or name resources.

Every supported TM number must have exactly one owner after staging. A project with duplicate, missing, or out-of-range assignments can be repaired only when the complete staged result restores one unique owner for every number.

Changing the move taught by a physical TM migrates Pokemon compatibility references in place without resizing or reordering the compatibility data. The item's disc icon is synchronized to the taught move's type in the same reviewed output. Ambiguous TM ownership or incompatible source data blocks output instead of guessing. This move migration is separate from the **TM number** control and does not change the item's identity or name resources.

## Revert A Selected Item To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage the complete verified base record for the selected item, including values that are visible but not individually editable.

For a physical TM, restoration also returns Pokemon compatibility to the exact verified base positions and restores the canonical elemental disc icon after checking Pokemon species and form identity. Unrelated compatibility positions and unrelated pending edits remain unchanged.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected item first. An item that cannot be matched safely to one exact verified base row is blocked with a diagnostic.

If unrelated items suddenly target Pokemon, or a converted item says it will have no effect, stop and follow the item recovery steps in troubleshooting before producing more output.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Dump Importer|Legends-Z-A-Dump-Importer]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
