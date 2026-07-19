# Pokemon Editor

The Sword and Shield Pokemon editor changes personal data, forms, base stats, abilities, evolutions, level-up learnsets, and compatibility groups.

## Before You Start

Validate a writable Sword or Shield project. Select the form-specific record you actually intend to change; forms have separate personal rows.

## How To Use It

1. Open **Editors > Pokemon** and search by Pokemon name.
2. Select a record and review its form and source.
3. Edit personal fields, evolution rows, learnset rows, or compatibility.
4. Stage the Pokemon, then review all pending values in [[Changes and Apply]].

## Important Fields And Behavior

- Base stats, types, abilities, held-item slots, catch rate, base experience, growth, size, gender, and form metadata where mapped.
- Evolution method, argument, target species, form, and level.
- Level-up move and level rows.
- Compatibility toggles grouped by their source table.

The evolution item selector uses the actual Sword and Shield item ID. Existing custom values are preserved and displayed by ID and name when a matching item can be resolved.

## Output And Safety

Personal, evolution, and learnset changes for one Pokemon can be staged together. KM Editor stages only the changed rows and keeps form records separate.

## Common Problems Or Limits

- **The wrong form changed:** confirm the selected personal row before staging.
- **An item or move is absent:** options are filtered to records the selected game can use.
- **Evolution text shows a numeric fallback:** the custom value is preserved, but its name may not exist in the loaded item data.

Related: [[Moves Editor]], [[Items Editor]], [[Wild Encounters Editor]], [[Sword and Shield Troubleshooting]]
