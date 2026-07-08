# Trade Pokemon Editor

This Legends Z-A page covers scripted trade Pokemon rewards.

The editor focuses on the received Pokemon payload. Request details are shown as labels when Z-A data exposes enough context, but script-linked requests stay with the trade event instead of being modeled as editable Pokemon rows.

## What It Shows

* Trade list with received Pokemon and request labels where available.
* Selected trade provenance.
* Received Pokemon species, form, level, held item, ball, ability mode, nature, gender, shiny mode, moves, and IV settings where present.
* Requested Pokemon label when the request is handled by script instead of a direct species row.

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
* Reviewing request labels and source provenance.
* Adjusting fixed traits on received trade Pokemon.

## Notes

Some requested Pokemon values are script linked. When the exact request is not a direct Pokemon row, KM Editor shows that state instead of inventing a species name.
