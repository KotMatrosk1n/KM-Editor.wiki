# Wild Encounters Editor

The Wild Encounters editor is for the Pokemon players actually run into: route slots, Wild Area tables, weather and condition variants, surfing, flying, fishing, shaking trees, and whatever else the encounter data decided to split into another table today.

## What It Shows

- Encounter table list with location, encounter type, condition, slot count, and source layer.
- Selected table details and source file.
- Slot records with species, form, probability, min level, and max level.
- Condition and slot tabs when a table has multiple editable sections.

## What You Can Edit

- Species and forms for editable slots.
- Slot probability.
- Min and max levels.
- Zone wide level changes through Apply to Entire Zone when available.

## Good For

- Rebuilding route and Wild Area encounters.
- Editing weather or condition specific encounter tables.
- Adjusting level curves across an entire zone.
- Checking source provenance for base and output encounter files.

## Notes

KM Editor validates encounter level pairs, probability totals, and empty weighted slots so invalid encounter tables are easier to catch before applying. Encounter math is already enough of a puzzle without the editor pretending everything is fine.
