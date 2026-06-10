# Static Encounters Editor

The Static Encounters editor is for scripted overworld and story encounter Pokemon. These are the encounters that are not just random grass doing random grass things.

## What It Shows

- Static encounter list with species, form, level, source, and rule summaries.
- Selected encounter details and source provenance.
- Grouped Pokemon-instance fields for identity, moves, traits, IVs, EVs, Dynamax, and capture or shiny behavior where mapped.

## What You Can Edit

- Species, form, level, held item, moves, ability, gender, nature, shiny behavior, Dynamax values, IVs, and EVs where available.
- Capture or encounter rule values that are mapped as editable.

## Good For

- Editing one-off overworld encounters.
- Adjusting story encounter Pokemon.
- Reviewing fixed IV or shiny-rule behavior.
- Keeping scripted encounter edits in the same pending change session as other Pokemon source edits.

## Notes

Static encounters often have special script context. KM Editor exposes mapped fields and provenance, but script behavior outside the loaded record may still matter. If an event script has opinions, the data table is not the whole conversation.
