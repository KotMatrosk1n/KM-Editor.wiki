# Wild Encounters Editor

The Wild Encounters editor is for the Pokemon players actually run into: route slots, Wild Area tables, weather and condition variants, surfing, flying, fishing, shaking trees, and whatever else the encounter data decided to split into another table today.

## What It Shows

- Encounter table list with location, game, and grouped encounter areas.
- Selected table details and source file.
- Slot records with species, form, probability, min level, and max level.
- Symbol or Hidden toggle for route tables that share the same location.
- Weather and condition tabs when a table has multiple editable sections.

```mermaid
flowchart TB
    A["Location row"] --> B{"Encounter method"}
    B --> C["Symbol"]
    B --> D["Hidden"]
    C --> E{"Condition"}
    D --> E
    E --> F["Normal"]
    E --> G["Weather"]
    E --> H["Fishing or shaking trees"]
    F --> I["Slots"]
    G --> I
    H --> I
```

If Symbol and Hidden entries are the same location, KM Editor groups them into one list row and lets you toggle between them in the editor. Locations with labels such as `(Surfing)` or `(Flying)` stay separate because those are different encounter zones.

## Vanilla Available Sections

Condition tabs are shown only when the matching vanilla Sword or Shield table actually has Pokemon in that section.

Some locations have empty placeholder subtables in the encounter archive. For example, Hidden Glimwood Tangle can have Fishing or Shaking Trees sections with all slots empty even though those encounters are not possible in vanilla. KM Editor hides those empty sections and does not write them during apply.

Sword and Shield are checked separately against their own vanilla encounter data, so a section is available only when it exists for the selected game.

## What You Can Edit

- Species and forms for editable slots.
- Slot probability.
- Min and max levels.
- Zone wide level changes through Apply to Entire Zone when available.
- Copying compatible slot values between Symbol and Hidden with Apply to Symbol or Apply to Hidden.
- Clearing a Sword or Shield slot by setting species, form, and probability to `0`.

## Symbol And Hidden Copy Buttons

| Button | Visible when | What it copies |
| --- | --- | --- |
| Apply to Symbol | Hidden is selected | Pokemon, percentages, and min/max levels into matching Symbol tables. |
| Apply to Hidden | Symbol is selected | Pokemon, percentages, and min/max levels into matching Hidden tables. |

If a matching Normal, weather, Fishing, or Shaking Trees table does not exist on the other side, KM Editor skips that condition instead of inventing one. Very polite. Very necessary.

## Clear Slot

Sword and Shield encounter slots can be cleared from the selected slot panel. Clear Slot writes species `0`, form `0`, and probability `0` for that slot.

The normal probability total check still applies before apply. If you clear a weighted encounter slot, the table still needs to total `100` after your edits.

Clear Slot is not available for Scarlet and Violet or Legends Z-A encounter editors.

## When To Use This

- Rebuilding route and Wild Area encounters.
- Editing weather or condition specific encounter tables.
- Adjusting level curves across an entire zone.
- Checking source provenance for base and output encounter files.

## Notes

KM Editor validates encounter level pairs, probability totals, and empty weighted slots so invalid encounter tables are easier to catch before applying. Encounter math is already enough of a puzzle without the editor pretending everything is fine.
