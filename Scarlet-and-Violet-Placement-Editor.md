# Placement Editor

This Scarlet and Violet page covers placement-style overworld records where KM Editor has mapped the row shape, including fixed symbols, coin symbols, visible items, hidden items, and roaming points.

It uses Scarlet and Violet placement data directly. The page is separate from [[Placement Editor]] because Scarlet and Violet placement files are not the same as Sword and Shield placement tables.

## What It Shows

* Placement object list with type, display name, coordinates, area labels, and source layer.
* Fixed symbol Pokemon data where the row has mapped Pokemon fields.
* Coin symbol data where the row is backed by mapped Scarlet and Violet encounter data.
* Visible and hidden item placement rows where item pool fields are mapped.
* Form-aware sprites for supported Pokemon and forms.
* Source file and layer provenance for the selected object.

```mermaid
flowchart LR
    A["Placement object"] --> B["Location"]
    A --> C["Pokemon data"]
    C --> D["Moves"]
    C --> E["Traits"]
    A --> F["Source provenance"]
```

## What You Can Edit

* Mapped Pokemon identity fields such as species, form, level, gender, ability, nature, shiny behavior, and Tera type where the selected object supports them.
* Fixed symbol and coin symbol move fields, with default moves resolved from Scarlet and Violet learnsets when the row uses default move behavior.
* IVs, EVs, held item, scale, and other mapped Pokemon fields where present.
* Alcremie sweet only when the selected species is Alcremie.
* Hidden item pool values such as item ID, emerge value, and drop count where the selected object supports them.

## Save Behavior

Saving a placement object stages only field level changes. KM Editor keeps the rest of the row as source data, then writes only the edited values during apply.

## Good For

* Reviewing fixed overworld Pokemon placement data.
* Editing hidden item pools without changing unrelated placement tables.
* Adjusting mapped Pokemon details on existing Scarlet and Violet placement rows.
* Checking how a placed Pokemon is sourced without routing through the Sword and Shield placement editor.

## Notes

The current editor focuses on existing mapped placement rows. Adding or removing placement objects is still future work.

Some Scarlet and Violet placement fields are intentionally shown as read-only when the meaning is not confirmed or when changing the value would require broader scene editing.
