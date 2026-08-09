# Scarlet And Violet Shops Editor

The Shops Editor covers friendly shop lineups and TM Machine recipes. These sources have different capabilities, so controls change with the selected row.

Select a row, confirm whether it is a shop lineup or a TM Machine recipe, edit only the controls offered for that source, and stage the result. Both appear in one editor because they are economy data, but they are not written as the same kind of list.

| Source | Ordered inventory changes | Scalar or recipe changes |
| --- | --- | --- |
| Friendly shop lineup | Change, add, remove, or replace supported inventory entries | Sort order and mapped unlock conditions |
| TM Machine recipe | Fixed order; no add, remove, or whole-list replacement | Move, LP cost, materials, and mapped region metadata |

## Shop Lineups

For supported shop inventories, KM Editor can:

- Change an item in an existing slot.
- Add or remove inventory entries.
- Replace the ordered inventory list.
- Edit sort order and mapped unlock conditions.
- Edit condition values and badge requirements where supported.

Inventory order matters. The preview and pending change summary show the resulting list before output.

Known unlock conditions use readable constrained choices. Unknown conditions remain visible as raw values rather than being forced into a misleading label.

Badge-gated rows store the gate twice: as a `BADGE#` condition value and as a numeric badge count. Editing either control keeps the pair synchronized. For example, selecting badge count `4` also stages `BADGE4`; a mismatched pair is not left for the game to interpret.

For example, replacing the third item in a five-item lineup keeps the other four entries in their original order. Adding an entry changes the resulting ordered list, so the preview is the clearest way to verify where it will appear.

## TM Machine Recipes

TM Machine rows can expose:

- Move.
- LP cost.
- Up to three material items and counts.
- Development number and region values where mapped.

TM Machine inventory order is fixed by its source. Add, remove, and whole list replacement controls are not offered for those rows.

Changing a recipe edits the mapped fields on that existing row. It does not reorder the machine catalog or prove that an arbitrary item is a real machine record.

## Shared Keys And Output

Source and layer labels identify the selected lineup or regional recipe table. A change to shared unlock or recipe data can affect more than one visible location, so review its key and source before staging.

```mermaid
flowchart LR
    A["Visible shop or machine entry"] --> B["Owning lineup or recipe key"]
    B --> C["Mapped ordered list or scalar fields"]
    C --> D["Stage shop change"]
    D --> E["Output plan names the owning table"]
    B --> F["Other consumers of the same shared key"]
```

Staging adds shop changes in [[Changes and Apply]]. The output plan preserves unrelated rows and lists every file that will be written. Existing loose output takes precedence over Base RomFS data when it supplies the same virtual path.
