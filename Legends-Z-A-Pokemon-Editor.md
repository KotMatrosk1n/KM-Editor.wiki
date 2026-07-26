# Legends Z-A Pokemon Editor

Pokemon Editor covers personal data, forms, evolutions, learnsets, and supported move compatibility. It shows every real personal row, including Pokemon not currently marked present; the empty None row is hidden.

## What You Can Edit

* base stats, types, abilities, catch rate, gender, growth, friendship, and yields;
* height, weight, model, hatch, form, regional Pokedex, and present state fields;
* evolution rows with mapped methods and arguments;
* level up learnsets;
* supported move compatibility, including machine compatibility matched by move ID.

Other Z-A editors offer only species marked present. If a Pokemon appears here but not in a trainer or encounter picker, check its present state.

## Pokédex Placement

Pokemon marked present and assigned to the Regular or Hyperspace Pokédex show a **Pokédex Placement** control. The verified stock mapping contains 364 active species: 232 in the Regular Pokédex and 132 in the Hyperspace Pokédex. Other personal rows do not occupy either Pokédex. Choose an occupied destination slot and stage a swap.

A swap within one Pokédex exchanges the two displayed numbers. A swap between Pokédexes exchanges the numbers and each species' Regular or Hyperspace membership. Every present form of a species receives the same placement.

Only occupied slots can be swapped. The complete placement must still cover every present species exactly once, keep both Pokédexes contiguous, and give every slot one owner. Repeated swaps compose into one pending mapping, and returning the mapping to its source state removes the pending placement change.

Placement writes the Pokemon personal data and Pokédex contents data as one reviewed batch. **Present In Game** changes must be applied separately from a placement swap, and marking a new species present does not add it to either Pokédex automatically. Malformed or unsupported Pokédex contents disable only the placement control so ordinary Pokemon fields remain available.

Use [[Dex Layout|Legends-Z-A-Dex-Layout]] when you want to move one species to an exact number, shift the entries between, or resize the Regular and Hyperspace Pokédexes. The Pokemon Editor control remains the faster pairwise Swap for two occupied slots and can stay in an ordinary Pokemon edit session.

## Evolution Items

Held item evolution methods use ordinary held item choices. Direct use methods use active item IDs and names from the Items Editor. The row and pending change display the assigned item, not the internal mapping value.

A new direct use item must first be enabled as an evolution item in [[Items Editor|Legends-Z-A-Items-Editor]]. Existing mappings are reused; new ones are allocated only after validation proves a safe slot. If the active project's capacity is unavailable or malformed, KM Editor blocks the write rather than guessing.

## Safe Writing And Recovery

When the current layout has room, KM Editor patches the existing record in place so unrelated bytes and neighboring rows stay unchanged. When an evolution, learnset, or compatibility vector must grow, the writer rebuilds the required structure while preserving other mapped and unmapped vectors and untouched fields.

Older malformed Pokemon Data output can produce implausible Pokedex numbers or damaged personal rows. When KM Editor can prove a safe recovery from clean base data, it loads recovered values, shows a warning, and writes the corrected structure with the next reviewed Pokemon Data apply. Existing custom evolutions and present state choices are preserved. If the base comparison is missing or ambiguous, recovery fails closed.

Egg and reminder compatibility are not exposed for arbitrary insertion through the machine controls.

See also: [[Dex Layout|Legends-Z-A-Dex-Layout]] · [[Items Editor|Legends-Z-A-Items-Editor]] · [[Changes and Apply]] · [[Settings]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
