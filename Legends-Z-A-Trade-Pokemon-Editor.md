# Trade Pokemon Editor

This Legends Z-A page covers scripted trade Pokemon sources.

The editor shows both the requested side and the received Pokemon side where Z-A data exposes them.

## What It Shows

* Trade list with requested and received Pokemon.
* Selected trade provenance.
* Received Pokemon species, form, level, held item, ball, ability mode, nature, gender, shiny mode, moves, and IV settings where present.
* Requested Pokemon label when the request is linked by script instead of a direct species row.

## What You Can Edit

* Received species and form.
* Received level.
* Held item and ball.
* Ability mode.
* Nature, gender, and shiny mode.
* Move slots.
* IV preset and individual IV fields where custom IV editing is available.

Species choices are filtered to Pokemon marked present in Z-A Pokemon Data.

## Save Behavior

Saving a trade stages mapped received Pokemon changes into the active session. Requested Pokemon labels are shown for review, but script-linked requests are not rewritten as direct species rows unless the data exposes that as an editable field.

## When To Use This

* Editing NPC trade rewards.
* Reviewing requested Pokemon labels and source provenance.
* Adjusting fixed traits on received trade Pokemon.

## Notes

Some requested Pokemon values are script linked. When the exact request is not a direct Pokemon row, KM Editor shows that state instead of inventing a species name.
