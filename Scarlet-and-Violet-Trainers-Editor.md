# Scarlet And Violet Trainers Editor

The Trainers Editor changes Scarlet and Violet trainer setup and party rows.

Select a trainer, edit the trainer-level battle settings or its party slots, then choose **Stage Trainer Changes**. You can retain edits across several trainers before submitting them together. Names, classes, locations, and source labels help identify the row, while the controls show the fields that can be written safely.

Trainer search uses the displayed name, ignoring case and surrounding spaces. Source identifiers and party data do not create additional name matches.

## Trainer Setup

The editable trainer-level fields are:

- Battle type and money rate.
- AI flags and the Strong Trainer setting.
- Whether the trainer can Terastallize.

Trainer name, class, location, and source information remain visible for identification. The current Scarlet and Violet writer does not expose class, class ball, trainer items, gift, or healing fields as editable controls.

AI choices edit the selected trainer's stored flags while preserving unrelated bits. **Double** represents one shared flag; there is no separate Raid choice for that same bit.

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

## Titan Partner Teams

The five Titan partner teams synchronize supported form 0 lead species changes with the corresponding scene actors. Alternate form identity changes are not supported for these teams. Their Can Terastallize control is disabled because enabling it can prevent the encounter from progressing. Existing enabled data offers an explicit disable draft; Stage, Review, Apply and YAML reject changes that leave a touched Titan team enabled. Other Arven fights and ordinary partners retain their controls.

[Titan Swapper](Titan-Swapper) owns the opponent's separate combat replacement. Changing Arven's lead does not select that opponent. Eligible unchanged output from older KM versions can be repaired as part of the next reviewed output, with current choices and unrelated edits preserved.

## Projected Stats

The editor can preview projected HP, Attack, Defense, Special Attack, Special Defense, and Speed from the selected species, form, level, nature, EVs, and IVs. These values are a preview. They are recalculated by the game and are not written as a separate trainer stat block.

## Stage Behavior

Staging records trainer and party field changes in [[Changes and Apply]]. Validation checks mapped ranges and references before output. It cannot prove that a custom team is balanced or that battle scripts outside the trainer row will select a particular party action.

**Stage Trainer Changes** submits the complete retained ordinary trainer and party draft as one ordered batch. Failure keeps every draft available, and success clears only the submitted values. **MAX IV** remains a separate action for the selected trainer.

Copied party members remain reusable across compatible destinations. A valid local draft in slot 2 lets you paste into slot 3 without staging slot 2 first; an empty or invalid slot 2 still blocks that continuation. For example, copy the first member, paste into the next two slots, adjust the new levels and moves, and stage once. Species-zero slots remain empty rather than representing an Egg.

Existing loose output may supply the active trainer table. Check the source layer when a party differs from the clean game data, and review the trainer ID, slot number, field summary, and target file before apply.

Related: [[Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]], [[Moves Editor|Scarlet-and-Violet-Moves-Editor]], [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]]
