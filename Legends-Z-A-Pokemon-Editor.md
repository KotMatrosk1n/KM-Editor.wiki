# Legends Z-A Pokemon Editor

Pokemon Editor covers personal data, forms, evolutions, learnsets, and supported move compatibility. It shows every real personal row, including Pokemon not currently marked present; the empty None row is hidden.

## What You Can Edit

* base stats, types, abilities, catch rate, gender, growth, friendship, and yields;
* height, weight, model, hatch, form, regional Pokedex, and present state fields;
* evolution rows with mapped methods and arguments;
* level up learnsets;
* supported move compatibility, including machine compatibility matched by move ID.

Other Z-A editors offer only species marked present. If a Pokemon appears here but not in a trainer or encounter picker, check its present state.

## Evolution Items

Held item evolution methods use ordinary held item choices. Direct use methods use active item IDs and names from the Items Editor. The row and pending change display the assigned item, not the internal mapping value.

A new direct use item must first be enabled as an evolution item in [[Items Editor|Legends-Z-A-Items-Editor]]. Existing mappings are reused; new ones are allocated only after validation proves a safe slot. If the active project's capacity is unavailable or malformed, KM Editor blocks the write rather than guessing.

## Safe Writing And Recovery

When the current layout has room, KM Editor patches the existing record in place so unrelated bytes and neighboring rows stay unchanged. When an evolution, learnset, or compatibility vector must grow, the writer rebuilds the required structure while preserving other mapped and unmapped vectors and untouched fields.

Older malformed Pokemon Data output can produce implausible Pokedex numbers or damaged personal rows. When KM Editor can prove a safe recovery from clean base data, it loads recovered values, shows a warning, and writes the corrected structure with the next reviewed Pokemon Data apply. Existing custom evolutions and present state choices are preserved. If the base comparison is missing or ambiguous, recovery fails closed.

Egg and reminder compatibility are not exposed for arbitrary insertion through the machine controls.

See also: [[Items Editor|Legends-Z-A-Items-Editor]] · [[Changes and Apply]] · [[Z-A Data Cache|Legends-Z-A-Data-Cache]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
