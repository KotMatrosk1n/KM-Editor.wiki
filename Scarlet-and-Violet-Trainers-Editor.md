# Scarlet And Violet Trainers Editor

The Trainers Editor changes Scarlet and Violet trainer setup and party rows. It does not reuse the trainer layout from another game family.

Select a trainer, edit the trainer-level battle settings or one of its six party slots, then stage the result. Names, classes, locations, and source labels help identify the row, while the controls show the fields that can be written safely.

## Trainer Setup

The editable trainer-level fields are:

- Battle type and money rate.
- AI flags and the Strong Trainer setting.
- Whether the trainer can Terastallize.

Trainer name, class, location, and source information remain visible for identification. The current Scarlet and Violet writer does not expose class, class ball, trainer items, gift, or healing fields as editable controls.

## Party Pokemon

Each of the six party slots can be filled or edited through supported fields:

- Species, form, level, held item, gender, and shiny setting.
- Ability mode, nature, EVs, and IVs.
- Move selection mode and four move slots.
- Tera type override.

The trainer-level **Can Terastallize** setting permits the battle mechanic. In the underlying data, this is the trainer `ChangeGem` value. A party Pokemon's `GemType` is that Pokemon's Tera type override. The data does not expose a separate reliable trainer field that chooses which party member will use it, so KM Editor does not invent one.

```mermaid
flowchart TD
    A["Trainer ChangeGem"] -->|Disabled| B["Trainer cannot use the mechanic"]
    A -->|Enabled| C["Battle logic may choose a party member"]
    D["Party slot GemType"] --> E["That Pokemon's Tera type override"]
    E --> C
```

This distinction matters when several party slots have fixed overrides. KM Editor can show those overrides, but an enabled trainer flag plus one fixed type is not proof of a stored target-slot field.

Several zero values have explicit semantics rather than meaning that data is missing:

| Stored choice | Editor meaning |
| --- | --- |
| Nature `0` | Default, using game behavior |
| Tera type `0` | Default, with no per-Pokemon override |
| Shiny mode `0` | Default or not forced |
| Shiny mode `1` | Forced shiny |

Random remains a separate explicit choice where the source supports it. The editor does not display every default row as forced non-shiny.

**MAX IV** stages all six IVs at 31 for every occupied party slot on the selected trainer. Empty slots are skipped, and IVs already at 31 do not create extra pending fields.

## Default Moves

When a party Pokemon uses default moves, KM Editor resolves its visible moves from the Pokemon's level up learnset at the trainer level. Editing any displayed move materializes all four visible slots and changes that Pokemon to manual moves. This prevents the three untouched slots from being lost when only one move is changed.

For example, if the resolved set displays A, B, C, and D and you replace C, the staged manual set is A, B, the replacement, and D. The other visible moves are carried into the row deliberately.

## Projected Stats

The editor can preview projected HP, Attack, Defense, Special Attack, Special Defense, and Speed from the selected species, form, level, nature, EVs, and IVs. These values are a preview. They are recalculated by the game and are not written as a separate trainer stat block.

## Stage Behavior

Staging records trainer and party field changes in [[Changes and Apply]]. Validation checks mapped ranges and references before output. It cannot prove that a custom team is balanced or that battle scripts outside the trainer row will select a particular party action.

Existing loose output may supply the active trainer table. Check the source layer when a party differs from the clean game data, and review the trainer ID, slot number, field summary, and target file before apply.

Related: [[Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]], [[Moves Editor|Scarlet-and-Violet-Moves-Editor]], [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]]
