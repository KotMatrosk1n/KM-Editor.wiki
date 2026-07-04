# Gift Pokemon Editor

This Legends Z-A page covers scripted gift Pokemon sources.

It includes starter gift handling where the intro row and the later gameplay row must be updated together.

## What It Shows

* Gift Pokemon list.
* Selected gift provenance.
* Species, form, level, held item, ball, ability mode, nature, gender, shiny mode, moves, and IV settings where present.
* Readable labels for game default, random, auto move, no move, and shiny mode values.

```mermaid
flowchart LR
    A["Gift row"] --> B["Pokemon fields"]
    B --> C["Species and level"]
    B --> D["Moves"]
    B --> E["Traits and IVs"]
```

## What You Can Edit

* Species and form.
* Level.
* Held item and ball.
* Ability mode.
* Nature, gender, and shiny mode.
* Move slots.
* IV preset and individual IV fields where custom IV editing is available.

Species choices are filtered to Pokemon marked present in Z-A Pokemon Data.

## Starter Gifts

Some starter gifts have paired source rows. KM Editor stages edits for the visible gift row and the linked gameplay row so the Pokemon you choose is the Pokemon received later.

## Save Behavior

Saving a gift stages mapped field changes into the active session. Starter gifts can stage linked row edits together when the game stores the intro choice and later received Pokemon separately.

## When To Use This

* Editing scripted gift Pokemon.
* Editing starter gift choices.
* Setting fixed moves, IVs, or shiny mode where supported.

## Notes

Move `None` means the stored slot is empty. Game default or auto move values use the game's own move selection behavior.
