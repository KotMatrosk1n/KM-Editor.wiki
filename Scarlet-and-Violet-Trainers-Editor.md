# Scarlet And Violet Trainers Editor

The Scarlet and Violet Trainers editor covers trainer setup, battle type, money rate, AI flags, trainer flags, and party Pokemon for Scarlet and Violet projects.

It uses Scarlet and Violet trainer data directly, while [[Trainers Editor]] remains the Sword and Shield trainer page.

## What It Shows

* Trainer list with ID, English name, class, battle type, team size, and source layer.
* Selected trainer details and source provenance.
* AI flags and trainer setup fields.
* Party Pokemon slots with species, form, level, held item, moves, traits, EVs, IVs, shiny mode, and Tera type.

## What You Can Edit

* Trainer battle type and money rate.
* AI flags and mapped trainer flags.
* Party species, form, level, held item, and moves.
* Gender, ability mode, nature, shiny mode, and Tera type.
* EVs and IVs for each party Pokemon.

```mermaid
flowchart LR
    A["Trainer"] --> B["Setup"]
    A --> C["AI flags"]
    A --> D["Party slots"]
    D --> E["Pokemon identity"]
    D --> F["Moves and traits"]
    D --> G["EVs and IVs"]
```

## Good For

* Rebuilding Scarlet and Violet trainer teams.
* Adjusting trainer difficulty.
* Setting trainer Pokemon Tera types.
* Reviewing automatic moves before deciding whether to make a party slot manual.

## Notes

When Scarlet and Violet use default trainer moves, KM Editor resolves the displayed moves from the Pokemon level up learnset at the trainer Pokemon level. If you edit one of those moves, KM Editor converts that party Pokemon to manual moves and keeps the other visible resolved moves instead of clearing them.

Nature value `0` is shown as `Default (game behavior)`. Tera type value `0` is shown as `Default (no override)`. Random remains a separate explicit option where the game data supports it.

Forced shiny is shown only when the loaded trainer row explicitly uses the forced shiny value.

