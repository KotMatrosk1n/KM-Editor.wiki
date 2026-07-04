# Placement Editor

This Scarlet and Violet page covers placement-style overworld records where KM Editor has mapped item placement data, including visible items, hidden items, and rummaging points.

It uses Scarlet and Violet placement data directly. The page is separate from [[Placement Editor]] because Scarlet and Violet placement files are not the same as Sword and Shield placement tables.

Scripted overworld Pokemon that used to sit beside placement data now live in [[Static Encounters Editor|Scarlet-and-Violet-Static-Encounters-Editor]]. That keeps placement focused on item objects and keeps Pokemon encounter editing in the editor built for Pokemon source rows.

## What It Shows

* Placement object list with object key, item or data summary, position, category, and source layer.
* Visible item scene points where KM Editor can find editable item and quantity fields.
* Hidden item pool rows where the item, emerge value, and drop count are mapped.
* Rummaging point rows where the item pool data is mapped.
* Source file and layer provenance for the selected object.

```mermaid
flowchart LR
    A["Placement object"] --> B["Location"]
    A --> C["Item data"]
    C --> D["Visible item"]
    C --> E["Hidden item or rummaging pool"]
    A --> F["Source provenance"]
```

## What You Can Edit

* Visible item ID and quantity where the scene point exposes compatible fields.
* Hidden item pool values such as item ID, emerge value, and drop count where the selected object supports them.
* Rummaging point item pool values where those fields are mapped.

## What It Does Not Edit

Placement is focused on mapped item objects. Scripted Pokemon sources live in [[Static Encounters Editor|Scarlet-and-Violet-Static-Encounters-Editor]], and freeform scene layout work is outside this editor.

## Save Behavior

Saving a placement object stages only field level changes. KM Editor keeps the rest of the row as source data, then writes only the edited values during apply.

Visible items are written back through the same scene traversal used to load the rows. If a visible item scene point does not expose an editable numeric item or quantity field, KM Editor reports that before writing output.

## When To Use This

* Reviewing visible, hidden, and rummaging item placement data.
* Editing hidden item pools without changing unrelated placement tables.
* Editing visible item scene points where the item fields are mapped.
* Checking how a placed item is sourced without routing through the Sword and Shield placement editor.

## Notes

The current editor focuses on existing mapped placement rows. Adding or removing placement objects is still future work.

Some Scarlet and Violet placement fields are intentionally shown as read-only when the meaning is not confirmed or when changing the value would require broader scene editing.
