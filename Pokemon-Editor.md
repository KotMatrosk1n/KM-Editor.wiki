# Pokemon Editor

The Pokemon editor is for the big stuff: personal data, forms, base stats, abilities, evolutions, compatibility, and level up learnsets. If you are rebuilding a dex or making route balance less sleepy, this is probably where you will spend time.

## What It Shows

- Pokemon records with ID, name, and types.
- Source file and layer provenance for the selected record.
- Base stats, abilities, catch rate, base experience, gender ratio, height, weight, and other personal metadata.
- Evolutions with readable condition labels where KM Editor can map them, plus level up learnset rows.
- Compatibility groups.

```mermaid
flowchart LR
    A["Pokemon list"] --> B["ID"]
    A --> C["Name"]
    A --> D["Types"]
    A --> E["Selected Pokemon details"]
    E --> F["Stats, abilities, source file"]
    E --> G["Evolutions"]
    E --> H["Learnset"]
    E --> I["Compatibility"]
```

The search box filters by Pokemon name only. Typing `Grou` should find Groudon, not every Ground type that happens to be standing nearby with a smug little type label.

## What You Can Edit

- Personal stat fields such as HP, Attack, Defense, Sp. Atk, Sp. Def, Speed, types, abilities, held item slots, catch rate, base experience, growth, and form related values where available.
- Evolution rows, including method, argument, species, form, and level.
- Learnset rows, including move and level.
- Compatibility toggles.

## When To Use This

- Rebalancing Pokemon stats and abilities.
- Adjusting learnsets.
- Changing evolution paths.
- Reviewing form specific records and source files with readable regional, cosmetic, legendary, and special form labels where available.

## Notes

The editor uses the same edit session flow as the other editors. Personal, evolution, and learnset edits can be saved together for one Pokemon before reviewing the final session on [[Changes and Apply]]. No need to play "which tab did I forget to save" roulette.
