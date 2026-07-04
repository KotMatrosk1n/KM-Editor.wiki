# Static Encounters Editor

This Legends Z-A page covers fixed Pokemon rows that belong to scripted or scenario-driven encounter data. These are not random wild spawner slots, and alpha-backed wild rows are kept in [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] instead of being duplicated here.

## What It Shows

* A compact static encounter list with index, species, level, and scenario.
* Selected encounter provenance and source file details.
* Species, form, level, held item, ball, ability mode, nature, gender, shiny mode, moves, and IV settings where present.
* Scenario labels derived from the encounter id, species, form, and known Z-A source context.
* Readable default and random sentinel labels for fields that use game default behavior.

The left list intentionally hides the clutter columns that do not help scanning Z-A rows. Encounter text, IV summaries, and source state are still available in the selected row panel where they have room to breathe.

## Scenario Labels

Scenario is not just "Scripted Pokemon" for every row anymore. KM Editor labels known rows by their actual context where possible:

* Boss battle rows keep boss species and variant context.
* Mega and Zygarde form context is kept when it matters for the selected row.
* Dimension Wild random rows use rank wording.
* Wild Zone, outside Wild Zone, dungeon, side mission, and story event rows use readable location or event labels.
* Truly unmapped rows fall back to the broad scripted label instead of inventing a fake name.

## What You Can Edit

* Species and form.
* Level.
* Held item and ball.
* Ability mode.
* Nature, gender, and shiny mode.
* Move slots.
* IV preset and individual IV fields where custom IV editing is available.

Species choices are filtered to Pokemon marked present in Z-A Pokemon Data.

## Save Behavior

Saving a static encounter stages only mapped field changes into the active session. Review and apply happen through [[Changes and Apply]], so static edits can be removed before output is written.

## Wild And Static Separation

Some Z-A data is easy to misread because an alpha wild encounter can point at encounter data that looks fixed. KM Editor treats rows referenced by wild spawners as wild-owned and keeps them out of the Static Encounters list. That keeps the editors from showing the same Pokemon in two places and asking the user to guess which one wins.

## When To Use This

* Editing fixed Z-A encounter Pokemon.
* Reviewing scripted encounter defaults.
* Changing shiny behavior where the row exposes shiny mode.
* Checking boss, story, mission, dungeon, or Dimension Wild scenario labels without reading raw encounter ids.

## Notes

Some rows intentionally use game default values. KM Editor shows those as readable choices instead of the stored sentinel number.

Static encounters can still have script context outside the loaded data row. The editor exposes mapped fields and provenance, but an event script may still affect when or how an encounter appears.
