# Pokemon Legends Z-A Editors And Tools

Pokemon Legends Z-A editors use Z-A owned data readers, cache access, and apply services. Shared desktop panels are reused where possible, but the backend behavior stays Z-A specific.

## Editors

### Pokemon

Pokemon data edits cover personal data, stats, types, abilities, breeding data, evolutions, learnsets, and move compatibility where the Z-A data exposes those tables. The Pokemon editor can show unavailable records for inspection, but unavailable species are filtered out of other Z-A editors.

### Trainers

Trainer editing loads trainer rows, trainer classes, battle metadata, AI flags, party references, and team slots with localized names where game text is available. Trainer names use readable labels when known and stable fallback labels when the game data does not provide a better display string.

### Moves

Move editing loads move type, category, power, accuracy, PP, flags, and stat change data. Move labels come from the Z-A text lookup when possible and fall back to a readable numbered label when the text entry is missing.

### Items

Item editing covers item type, prices, bag metadata, use flags, use effects, stat boosts, EV values, and related item behavior fields. TM item rows expose the taught move when that row supports it.

### Placement

Placement editing covers supported Z-A spawner and object transform rows. It exposes object names, position, rotation, attach transform fields, provenance, and Pokemon spawner context for supported records.

### Wild Encounters

Wild Encounters loads Z-A Pokemon spawner tables and the linked encounter data that defines species, form, levels, probability, and conditions. The editor resolves encounter references when the matching data exists and reports unresolved references instead of guessing.

### Static Encounters

Static Encounters loads fixed encounter rows from Z-A encounter data and supports editable Pokemon details, IV settings, shiny mode, moves, held item, ability mode, nature, gender, and related fields where those rows expose them.

### Gift Pokemon

Gift Pokemon edits Z-A gift rows, including starter gift pairs that need both the intro row and the later receive or battle row updated together. The editor writes species, level, item, moves, IV settings, ability mode, nature, gender, shiny mode, and ball values where the row supports those fields.

### Trade Pokemon

Trade Pokemon edits NPC trade rows, including requested Pokemon, received Pokemon, level, held item, moves, IV settings, ability mode, nature, gender, shiny mode, and ball values where the data exposes those fields.

### Shops

Shops edits shop inventory rows, item choices, display order, and condition fields with readable condition labels when the meaning is known. Condition values remain numeric when the game data needs raw arguments.

## Tools

### Game Dump

Game Dump exports supported Z-A editor data to readable files and a manifest. It follows the selected game and only offers categories the Z-A workflow can load.

### Dump Importer

Dump Importer can preview supported Z-A dump files and stage accepted edits into the normal Changes flow. Unsupported files remain rejected with diagnostics.

### Mod Merger

Z-A Mod Merger combines compatible folder or archive based mods into an output root. It keeps the merge workflow separate from Sword and Shield and Scarlet and Violet merge behavior.

## Advanced Editors

### Type Chart

The Z-A Type Chart editor edits the Z-A type effectiveness table through the Z-A workflow service and stages the result through the normal output flow.

### Fashion Unlock

Fashion Unlock exposes the Z-A fashion unlock workflow when the selected project supports it. It stays scoped to Z-A and does not reuse Scarlet and Violet patch assumptions.

## Output

Most Z-A editors save local field changes into the active edit session. Apply from Changes and choose Standalone, Trinity Mod Manager, or Trinity Bypass output for normal editor data.

## Notes

If a picker hides a Pokemon that appears in Pokemon Data, that usually means the Pokemon record is not marked present for Z-A use. Keep the record visible in Pokemon Data for inspection, but choose an available species for gifts, trades, encounters, trainers, and similar data.
