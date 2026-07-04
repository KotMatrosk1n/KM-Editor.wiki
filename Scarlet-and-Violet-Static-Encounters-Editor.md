# Static Encounters Editor

This Scarlet and Violet page covers scripted overworld Pokemon symbol rows and linked scene-only point data. These are fixed Pokemon sources, not random wild encounter tables and not item placement rows.

It is separate from [[Static Encounters Editor]] because Scarlet and Violet store this data differently from Sword and Shield. It is also separate from [[Placement Editor|Scarlet-and-Violet-Placement-Editor]] so item placement and scripted Pokemon editing stay in their own lanes.

## What It Shows

* Static encounter list with species, form, level, source layer, and rule summaries.
* Selected encounter details and source provenance.
* Form-aware sprites where the form metadata is known.
* Grouped Pokemon fields for identity, moves, traits, IVs, EVs, scale, Tera type, item drops, AI behavior, and spawning where mapped.

```mermaid
flowchart LR
    A["Static encounter"] --> B["Pokemon identity"]
    A --> C["Moves and traits"]
    A --> D["IVs, scale, and Tera type"]
    A --> E["Scene-only behavior"]
    A --> F["Source provenance"]
```

## What You Can Edit

* Species, form, level, held item, ability, gender, nature, shiny behavior, and Tera type where mapped.
* Move slots and move mode where mapped.
* IVs, flawless IV count, scale values, and Alcremie sweet where mapped.
* Event, battle, drop, AI, spawn, and respawn fields where the selected row exposes them.

## List Organization

The list is meant to show the Pokemon source first and the rule summary second. Placement-only rows stay out of this editor, so the left side does not become a mixed pile of item points and scripted Pokemon.

## Shiny Lock Removal

Remove Static Shiny Lock stages shiny lock edits for supported static encounters that are not already random. The edits go through [[Changes and Apply]] like other Scarlet and Violet session edits.

## Save Behavior

Saving a static encounter stages only field level changes. KM Editor keeps the rest of the source row intact and writes only the edited values during apply.

Static encounter loading uses the Scarlet and Violet data cache when cache support is enabled for the project, so reopening the editor can reuse warmed placement and label data instead of paying the full cold archive load again.

## When To Use This

* Moving fixed overworld Pokemon editing out of Placement.
* Adjusting scripted encounter Pokemon without touching wild encounter tables.
* Removing supported static shiny locks through the normal review flow.
* Reviewing scene-only behavior values beside the Pokemon source row.

## Notes

Static encounter rows often have script context outside the data KM Editor displays. The editor exposes mapped fields and provenance, but unrelated event scripts may still affect when or how an encounter appears.

Adding or removing static encounter rows is still future work.
