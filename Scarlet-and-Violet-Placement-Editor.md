# Scarlet And Violet Placement Editor

The Placement Editor separates item related world data into three categories. Fixed Pokemon and coin symbols belong in the [[Static Encounters Editor|Scarlet-and-Violet-Static-Encounters-Editor]].

Start by choosing **Visible Items**, **Hidden Items**, or **Rummaging Points**. The category tells you what the selected row owns: one mapped scene object's item fields, a shared hidden-item pool, or a shared rummaging rule.

```mermaid
flowchart TD
    A["Placement category"] --> B["Visible Item"]
    A --> C["Hidden Item"]
    A --> D["Rummaging Point"]
    B --> E["Edit item ID and quantity on a mapped scene point"]
    C --> F["Edit a pool used by one or more hidden-item points"]
    D --> G["Edit category, pattern, and item choices"]
```

## Visible Items

Visible Items come from world scene data. KM Editor can change the item ID and quantity when the selected point exposes the supported numeric fields. The scene writer updates only those two properties and preserves the surrounding scene structure.

If a scene point does not expose a compatible numeric item or quantity property, that field is not treated as writable. The writer checks the same mapped traversal again before output instead of adding a guessed property to the scene.

The following scene values are shown for identification but remain read-only:

- Position and rotation.
- Point name and point type.
- Scene links, keys, and other related scene properties.

Coordinates are intentionally not editable. They are not proven safe for general scene writeback, and changing an unrelated number in a scene file is not an acceptable substitute for a mapped coordinate editor.

For example, changing a visible pickup from item 17 with quantity 1 to item 25 with quantity 3 updates those two mapped values. Its position, rotation, point identity, and scene links remain the values loaded from the source.

## Hidden Items

Hidden Item rows are item pool tables, not scene coordinates. Each mapped pool can expose up to ten slots with:

- Item.
- Emerge value.
- Drop count.

Paldea, Kitakami, Blueberry, and Link Club sources remain separately labeled where present. Editing a pool changes every hidden item point that uses that table row.

This shared ownership is the important difference from Visible Items. If five scene points reference the same hidden-item pool row, changing slot 1 in that row changes the result available to all five points. It does not create five independent slot edits.

## Rummaging Points

Rummaging Points expose their category, pattern, and up to five item choices. These are pool rules for rummaging behavior, not movable world objects.

Changing one item choice edits the mapped pool rule. It does not move the rummaging point or alter unrelated scene geometry.

## Stage Behavior

Staging adds only mapped fields in [[Changes and Apply]]. Visible item output preserves scene coordinates and unrelated properties. Hidden and rummaging output rebuilds the mapped table while retaining untouched rows.

Check source and layer labels before editing. Existing loose output can supply the selected row, and a shared pool may affect more locations than its display name alone suggests.

## What This Editor Does Not Do

- It does not move world objects.
- It does not add or remove scene points.
- It does not edit fixed or coin symbol Pokemon.
- It does not turn hidden item pools into coordinate-based placements.
