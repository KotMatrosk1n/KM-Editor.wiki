# Scarlet And Violet Static Encounters Editor

The Static Encounters Editor handles scripted overworld Pokemon from two distinct sources:

- Fixed Symbols from `world/data/field/fixed_symbol/fixed_symbol_table/fixed_symbol_table_array.bin`.
- Coin Symbols from `world/data/event/pokedata/eventBattlePokemon/eventBattlePokemon_array.bin`.

Use this editor for Fixed and Coin Symbol Pokemon; [[Placement|Scarlet-and-Violet-Placement-Editor]] handles item-related world data.

Choose the source category, select an existing encounter row, edit its mapped Pokemon fields, then stage it in [[Changes and Apply]]. Scene context helps identify the encounter but is not arbitrary scene data that the writer can change.

```mermaid
flowchart LR
    A["Scene context and links"] -->|Read-only identification| C["Selected static encounter"]
    B["Fixed or Coin Pokemon row"] -->|Editable mapped values| C
    C --> D["Stage field changes"]
    D --> E["Write the owning Pokemon table"]
```

## Fixed Symbols

Mapped rows can include species, form, level, gender, shiny setting, IV mode, guaranteed IVs, moves, ability mode, scale, Tera type, Alcremie sweet, AI values, and spawn or respawn behavior.

Scene coordinates, point names, story flags, and scene links are shown for context but remain read-only. The editor changes the mapped Pokemon table, not arbitrary scene geometry or scripts.

## Coin Symbols

Coin Symbol rows can expose species, form, level, gender, shiny setting, IV settings, held item, drops, nature, ability mode, moves, Tera type, scale, and ribbon values. Linked scene information such as the first coin number is shown for identification and remains read-only.

The **Nature** fields for both chest and roaming Coin Symbols show localized nature names.

## Default Moves

When a static Pokemon uses default moves, KM Editor resolves its visible moves from the level up learnset. Editing one move materializes a complete manual move set so the untouched visible slots are preserved.

For example, suppose the resolved default set displays moves A, B, C, and D. Replacing only B stages a manual set of A, the replacement, C, and D. Writing only the one changed slot would lose the source's automatic-move state without preserving the other visible choices, so KM Editor writes the complete set.

## Shiny Lock Removal

**Remove Static Shiny Lock** stages supported nonrandom static shiny settings through the normal change session. Review the affected records before apply. Scripts outside the mapped encounter row may still impose additional encounter behavior.

## Stage Behavior And Limits

Staging adds field-level edits in [[Changes and Apply]]. Unchanged row data is preserved, and the output plan identifies each target file. Adding or removing static rows is not supported.

Use [[Wild Encounters|Scarlet-and-Violet-Wild-Encounters-Editor]] for random encounter slots and [[Tera Raids|Scarlet-and-Violet-Tera-Raids-Editor]] for raid Pokemon.
