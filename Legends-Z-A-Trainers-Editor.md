# Trainers Editor

This Legends Z-A page covers trainer rows and trainer Pokemon.

It uses Z-A trainer data and Z-A label lookup. It does not share Sword and Shield or Scarlet and Violet trainer services.

## What It Shows

* Trainer list with readable names from stable trainer records and localized game text, with mapped fallback labels only where the files do not provide a useful name.
* Trainer class, battle metadata, rank, money, and AI flags.
* Selected trainer provenance.
* Up to six trainer Pokemon slots with species, form, level, held item, moves, gender, ability, nature, EVs, IVs, and shiny state where those fields are present.
* Projected party stats when KM Editor can calculate them from the selected Pokemon, form, level, nature, EVs, and IVs.

```mermaid
flowchart LR
    A["Trainer"] --> B["Trainer fields"]
    A --> C["Party Pokemon"]
    C --> D["Species, form, level"]
    C --> E["Moves, ability, nature"]
    C --> F["EVs and IVs"]
```

## What You Can Edit

* Trainer rank.
* Money.
* Mega Evolution flag.
* Last hand flag.
* AI flags.
* Party species, form, level, held item, moves, gender, ability, nature, EVs, IVs, and shiny state across all six party slots.

## Projected Stats

The party slot panel shows projected HP, Attack, Defense, Special Attack, Special Defense, and Speed where the loaded Z-A Pokemon data is available. Changing species, form, level, nature, EVs, or IVs refreshes the preview before you save the trainer edit.

Projected stats are a preview for team building. They are not a separate trainer field.

## Species Choices

Trainer Pokemon species choices are filtered to Pokemon marked present in Z-A Pokemon Data. This prevents trainer teams from being edited to unavailable species through the picker.

## Names And Classes

Trainer names prefer stable trainer records and resolved game text when they are available. Search includes record identifiers so a row remains findable even when its visible name is localized. For generated rows that do not have a useful localized name, KM Editor falls back to readable labels based on rank, mission, side mission, infinite battle, trainer class, and similar row context.

Trainer classes are resolved from Z-A trainer class data where available. If a row still shows a broad class label, that is the best class value the current data provides for that row.

Hyperspace Trainer names remain enumerated so similarly named rows are easy to distinguish. Their Class column uses the matching localized character classification from the game files, with the trainer type retained only as a fallback when that text cannot be resolved.

## When To Use This

* Editing trainer parties.
* Adjusting trainer rewards and battle behavior fields.
* Reviewing trainer labels and source provenance.

## Notes

If a trainer name is still generic, KM Editor did not have a better resolved game text or mapped fallback label for that row.
