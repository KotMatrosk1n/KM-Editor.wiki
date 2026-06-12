# Placement Editor

The Placement editor is for overworld object placement: coordinates, transforms, object IDs, script links, map context, and source provenance. In other words, "why is this thing here?" with fewer shrug emojis.

## What It Shows

- Placement object list with map and object identifiers.
- Selected object details including position, rotation, scale, model or object information, and source file.
- Grouped edit fields for transform, object identity, script references, and mapped placement metadata.

## What You Can Edit

- Coordinates and transform related values where mapped.
- Object identifiers and related placement metadata.
- Script or event linkage fields where mapped.

## Good For

- Inspecting overworld object placement.
- Adjusting object positions.
- Auditing objects linked to scripts.
- Reviewing placement changes in the output layer.

## Notes

Placement records can contain unknown or partially mapped fields. KM Editor shows read only or disabled fields when direct editing is not considered safe yet. Seeing the raw context is useful; editing mystery fields for sport is less useful.
