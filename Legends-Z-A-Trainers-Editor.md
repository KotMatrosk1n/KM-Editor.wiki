# Legends Z-A Trainers Editor

Trainers Editor changes mapped trainer settings and parties of up to six Pokemon.

## What You Can Edit

Trainer fields:

* rank and money rate;
* AI flags;
* Mega Evolution and Last hand flags.

Party fields:

* species, form, level, and held item;
* four moves;
* gender, ability mode, nature, EVs, IVs, and shiny state.

Species choices come from Pokemon marked present in Z-A Pokemon Data.

**MAX IV** stages all six IVs at 31 for every occupied party slot on the selected trainer. Empty slots are skipped, and IVs already at 31 do not create extra pending fields.

## Names, Classes, And Stat Previews

Names and classes prefer localized text from the active project, with stable record context used when useful text is unavailable. Hyperspace trainer names stay numbered so similar rows remain distinguishable; their Class column uses the matching localized character classification when present and a generic fallback otherwise.

Projected HP, Attack, Defense, Special Attack, Special Defense, and Speed update as party fields change. These values are a team building preview, not extra fields written to the trainer record.

Staging records mapped trainer and party changes in the normal Changes session. Search includes stable record context, so localized or broadly named rows remain findable.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Moves Editor|Legends-Z-A-Moves-Editor]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
