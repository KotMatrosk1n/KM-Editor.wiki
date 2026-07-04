# Trainers Editor

This Scarlet and Violet page covers trainer setup, battle type, money rate, AI flags, trainer flags, and party Pokemon.

It uses Scarlet and Violet trainer data directly, while [[Trainers Editor]] remains the Sword and Shield trainer page.

## What It Shows

* Trainer list with ID, English name, class, battle type, team size, and source layer.
* Selected trainer details and source provenance.
* AI flags and trainer setup fields.
* Up to six party Pokemon slots with species, form, level, held item, moves, traits, EVs, IVs, shiny mode, and Tera type.
* Projected party stats when KM Editor can calculate them from the selected Pokemon, form, level, nature, EVs, and IVs.

## What You Can Edit

* Trainer battle type and money rate.
* AI flags and mapped trainer flags.
* Party species, form, level, held item, and moves across all six party slots.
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

## Projected Stats

The party slot panel shows projected HP, Attack, Defense, Special Attack, Special Defense, and Speed where the loaded Pokemon data is available. Changing species, form, level, nature, EVs, or IVs refreshes the preview before you save the trainer edit.

Projected stats are a design preview, not a separate field in the trainer file. Save writes the trainer party values, and the game still calculates battle stats from those values at runtime.

## When To Use This

* Rebuilding Scarlet and Violet trainer teams.
* Adjusting trainer difficulty.
* Setting trainer Pokemon Tera types.
* Reviewing automatic moves before deciding whether to make a party slot manual.

## Notes

When Scarlet and Violet use default trainer moves, KM Editor resolves the displayed moves from the Pokemon level up learnset at the trainer Pokemon level. If you edit one of those moves, KM Editor converts that party Pokemon to manual moves and keeps the other visible resolved moves instead of clearing them.

Nature value `0` is shown as `Default (game behavior)`. Tera type value `0` is shown as `Default (no override)`. Random remains a separate explicit option where the game data supports it.

Forced shiny is shown only when the loaded trainer row explicitly uses the forced shiny value.
