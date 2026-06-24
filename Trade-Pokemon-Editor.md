# Trade Pokemon Editor

The Trade Pokemon editor is for in game trades: what the NPC asks for, what the player receives, and the details attached to that received Pokemon.

It supports Sword and Shield plus Scarlet and Violet. The visible editor is shared, but each game family uses its own data reader and writer.

## What It Shows

* Trade list with requested Pokemon, received Pokemon, level, nickname or trainer context where available, and source.
* Selected trade details, provenance, and relearn move information.
* Pokemon instance edit groups for the received Pokemon.
* Scarlet and Violet specific fields such as Tera type, scale, event label, and requested Pokemon data where present.

```mermaid
flowchart LR
    A["In game trade"] --> B["Requested Pokemon"]
    A --> C["Received Pokemon"]
    C --> D["Moves and relearn moves"]
    C --> E["Traits and IVs"]
    C --> F["Shiny behavior"]
    F --> G["Remove Trade Shiny Lock"]
```

## What You Can Edit

* Requested species and received species.
* Form, level, held item, ability, gender, nature, shiny behavior, Tera type, and IVs or EVs where mapped.
* Relearn moves.
* Trainer or memory related values where available.

## Shiny Lock Removal

Remove Trade Shiny Lock stages shiny lock edits for received trade Pokemon that are not already random. The confirmation popup explains the action before anything is staged.

For Scarlet and Violet, bulk shiny lock removal uses the Scarlet and Violet batch edit path so related rows share one pending edit session instead of applying one slow single field path at a time.

## When To Use This

* Reworking in game trade rewards.
* Adjusting required trade Pokemon.
* Customizing received Pokemon traits and moves.
* Editing Scarlet and Violet trade Pokemon without routing through Sword and Shield trade data.

## Notes

Trade records can interact with text and scripts. Use [[Text Viewer]] if the visible trade dialogue also needs to match the edited trade. Nothing says polished like the NPC asking for the wrong Pokemon.
