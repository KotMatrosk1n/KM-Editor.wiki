# Gift Pokemon Editor

The Gift Pokemon editor handles supported Sword and Shield plus Scarlet and Violet scripted gift Pokemon: eggs, event gifts, fixed IV gifts, held items, moves, shiny rules, and the other little details that make a gift feel intentional instead of "here is a Bulbasaur shaped shrug."

## What It Shows

- Gift list with species, form, level, egg status, IV mode, and source.
- Selected gift details and source provenance.
- Pokemon instance fields for species, form, level, held item, moves, ability, gender, nature, shiny behavior, IVs, EVs, and related gift metadata.

```mermaid
flowchart LR
    A["Gift Pokemon"] --> B["Species and level"]
    A --> C["Moves and held item"]
    A --> D["IVs and EVs"]
    A --> E["Shiny behavior"]
    E --> F["Remove Gift Shiny Lock"]
```

## What You Can Edit

- Gift identity values such as species, form, and level.
- Held item and move data.
- Ability, gender, nature, and shiny behavior.
- IV and EV values where mapped.
- Egg or fixed IV related fields where available.

## Shiny Lock Removal

Remove Gift Shiny Lock stages shiny lock edits for gifts that are not already random. The button asks for confirmation and then sends the edits to [[Changes and Apply]], because surprise permanent changes are not the vibe.

## When To Use This

- Editing starter style or event gift Pokemon.
- Fixing gift moves and held items.
- Tuning fixed IVs and shiny behavior.

## Notes

Shiny lock defaults are interpreted from the loaded data. Use Random, Never Shiny, Always Shiny, Star Shiny, or Square Shiny according to the intended gift behavior. Random should mean random, not surprise permanent sparkle mode.
