# Placement Editor

The Placement editor is for Sword and Shield overworld object placement: coordinates, transforms, object IDs, script links, map context, and source provenance. In other words, "why is this thing here?" with fewer shrug emojis.

## What It Shows

* Searchable placement object list with map, category, object identity, Pokemon or item context, position, and source layer.
* Category filters for field and hidden items, NPCs and trainers, Pokemon encounters, travel and navigation, world objects, messages and prompts, triggers and volumes, and path or technical records.
* Resolved names for known items, Pokemon, maps, object hashes, links, and message or work references where KM Editor has a name table. `StaticObject` SpawnID references include the matching zero based Static Encounter label, species, level, and hash.
* Selected object details grouped by transform, identity, references, Pokemon data, item data, bounds, ranges, and advanced fields.
* Raw scalar fields when the underlying Placement table exposes a value that can be patched directly.

## What You Can Edit

* Field and hidden item identity and quantity values.
* Coordinates, rotation, scale, and other transform values where the selected object carries them.
* Object identity, script linkage, message references, work or flag references, and related mapped hashes.
* Pokemon placement values such as species, form, level, move, gender, ability, nature, shiny behavior, IVs, EVs, and held item where the object type has those fields.
* Raw scalar, string, and hash fields that are present in the object layout. Unknown fields keep neutral labels and tooltips so you can inspect them without pretending the name is known.

## Save Behavior

Saving a Placement object stages only the fields that actually changed. That keeps small edits fast and avoids trying to patch fields that are visible for context but absent from a specific object's binary layout.

## When To Use This

* Inspecting overworld object placement.
* Adjusting object positions.
* Editing field and hidden item placements.
* Auditing NPC, trainer, Pokemon, item, message, and trigger records linked to scripts or maps.
* Reviewing placement changes in the output layer.

## Notes

Placement records can contain unknown or partially mapped fields. KM Editor still shows that context, and editable unknown fields use neutral names plus tooltips until the meaning is confirmed.
