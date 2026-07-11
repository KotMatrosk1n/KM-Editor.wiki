# Pokemon Editor

This Scarlet and Violet page covers personal data, forms, base stats, abilities, evolutions, level up learnsets, and TM compatibility.

It uses Scarlet and Violet data files directly. The page is separate from [[Pokemon Editor]] because Scarlet and Violet store and group several fields differently from Sword and Shield.

## What It Shows

* Pokemon records that are present in the Scarlet and Violet personal table.
* Source file and layer provenance for the selected record.
* Form-aware sprites with static fallbacks for supported Scarlet and Violet forms when an animated sprite is not available.
* Base stats, types, abilities, catch rate, base experience, gender ratio, growth, EV yield, height, weight, and related personal metadata.
* Evolutions with named Scarlet and Violet evolution conditions where they are mapped. Held item methods use normal held item choices. Direct use methods use real item IDs from active item metadata and only show items marked for evolution use.
* Level up learnsets.
* TM compatibility built from the loaded Scarlet and Violet TM item catalog.

```mermaid
flowchart LR
    A["Pokemon list"] --> B["Selected Pokemon"]
    B --> C["Personal data"]
    B --> D["Evolutions"]
    B --> E["Learnset"]
    B --> F["TM compatibility"]
    F --> G["TM item catalog"]
```

## What You Can Edit

* Base stats, types, abilities, catch rate, gender ratio, growth, EV yield, and mapped personal fields.
* Final Base EXP. KM Editor writes the Scarlet and Violet internal addend value behind the scenes.
* Evolution rows, including method, argument, species, form, and level where mapped. Held item evolution methods use normal held item choices, while direct use methods use eligible current item rows instead of legacy parameter values.
* Learnset rows, including move and level.
* TM compatibility toggles.
* Remove or restore EXP yield across Pokemon records.
* Remove or restore EV yield across Pokemon records.

## Save Behavior

Personal data, evolution, learnset, and TM compatibility edits are staged into the active session and reviewed through [[Changes and Apply]]. Batch EXP and EV yield actions stage normal Pokemon edits as well, so they can be reviewed before output is written. Pleasantly boring, which is exactly what bulk edits should be.

## When To Use This

* Rebalancing Pokemon stats and abilities.
* Adjusting level up moves.
* Changing evolution paths.
* Reviewing Scarlet and Violet form records with readable regional, cosmetic, legendary, and special form labels where available.
* Checking actual Scarlet and Violet TM compatibility instead of a generic move list.

## Notes

Scarlet and Violet store Base EXP as a formula plus an addend. KM Editor shows the final Base EXP value users expect, then writes the required internal value during apply.

The visible Pokemon list uses the Scarlet and Violet present flag. It is not filtered only by regional dex membership, because transfer and DLC available Pokemon can be present even when they are not part of one regional dex.

Empty Egg Moves and Reminder Moves groups are hidden when a record has no entries for those groups. Current compatibility editing focuses on TM toggles. Broader non TM compatibility insertion is still future work.
