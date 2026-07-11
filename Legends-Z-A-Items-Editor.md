# Items Editor

This Legends Z-A page covers item data, prices, bag metadata, use flags, use effects, and TM assignments.

It uses Z-A item tables directly and keeps Z-A item price fields separate from Scarlet and Violet item pricing.

## What It Shows

* Item list with resolved item names when text is available.
* Item type, bag pocket, sort order, stack cap, and source provenance.
* Base shop price.
* Mega Shard price.
* Colorful Screw price.
* Separate Can use on Pokemon and Evolution Item values. Pokemon usability is derived from the item's actual use effects, while Evolution Item remains an editable flag.
* Stat boosts and EV related fields.
* TM move assignment when the selected item is a TM record.
* TM taught move names based on the selected item's current TM assignment.

## What You Can Edit

* Item type.
* Price fields.
* Bag pocket and stack cap.
* TM move on TM item records.
* Use flags, the Evolution Item flag, use effects, boosts, and mapped effect fields.

## Save Behavior

Saving an item stages mapped field changes into the active session. The current Evolution Item flag feeds direct use evolution choices in [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], so a custom item becomes selectable only when its active metadata marks it for evolution use. TM move changes stay on the real item record, so the item list, shop selectors, and TM labels follow the move the item currently teaches. Price edits imported through [[Dump Importer|Legends-Z-A-Dump-Importer]] use the same review and apply path as manual edits.

## Dump Importer

The Z-A Dump Importer can stage item price edits into this workflow from CSV, TSV, or JSON files. See [[Legends Z-A Dump Importer|Legends-Z-A-Dump-Importer]].

## When To Use This

* Editing shop economy values.
* Adjusting item bag behavior.
* Reviewing and changing TM assignments.
* Checking which move a Z-A TM item currently teaches.
* Applying item price passes from Game Dump output.

## Notes

TM fields only apply to TM item records. KM Editor keeps those controls disabled for non TM records.

Technical machine rows use the Z-A item table and sort order, not Scarlet and Violet item IDs. High numbered TMs such as TM101 stay selectable as real Z-A item records.

Normal item type 7 rows display as Pokemon Item. Mega Stones remain identifiable through their Mega Stones bag category instead of treating every type 7 item as a Mega Stone.
