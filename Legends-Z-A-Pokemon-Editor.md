# Pokemon Editor

This Legends Z-A page covers Pokemon personal data, evolutions, learnsets, and move compatibility.

It is separate from [[Pokemon Editor]] and [[Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]] because Z-A uses its own Trinity data tables and availability rules.

## What It Shows

* Real Pokemon records from the Z-A personal table, including rows not marked present in Z-A.
* Source file, source layer, and file state for the selected record.
* Static and animated sprites with form fallback behavior and readable regional or Mega form labels where available.
* Present state so unavailable Pokemon can be inspected and adjusted without being offered in other editors.
* Base stats, types, abilities, catch rate, gender ratio, growth, EV yield, height, weight, and related personal fields.
* Evolutions with mapped methods and readable condition arguments where known. Held item methods use normal held item choices, while direct use methods use real item IDs from the active item metadata and only show rows marked as evolution items.
* Level up learnsets.
* Move compatibility groups for supported compatibility data, with TM rows resolved from the Z-A item list.

```mermaid
flowchart LR
    A["Pokemon list"] --> B["Selected Pokemon"]
    B --> C["Personal data"]
    B --> D["Evolutions"]
    B --> E["Learnsets"]
    B --> F["Move compatibility"]
```

## What You Can Edit

* Base stats and battle basics.
* Types, abilities, catch rate, gender ratio, growth, and related personal fields.
* EV yield and EXP yield controls.
* Evolution rows where the method and arguments are mapped. Held item evolution methods use normal held item choices. Direct use evolution methods use eligible current item rows instead of legacy parameter values.
* Learnset rows and move levels.
* Compatibility toggles for supported groups. TM compatibility is matched by move id and limited to the moves represented by Z-A TM items.

## Availability

Pokemon Data shows every real personal data row it can load. The empty `0 None` row stays hidden, but Pokemon rows that exist in the table remain visible even when `Present In Game` is false.

Gift Pokemon, Trade Pokemon, Wild Encounters, Static Encounters, Trainers, and similar pickers only offer species marked present in Z-A Pokemon Data.

## Save Behavior

Personal data, evolution, learnset, and compatibility edits are staged into the active session and reviewed through [[Changes and Apply]]. When an edit fits the existing table layout, KM Editor patches the current row so unrelated bytes and neighboring records stay intact. Edits that require a vector to grow use the table writer path instead. Availability edits matter because other Z-A species pickers read the present list from Pokemon Data.

## When To Use This

* Rebalancing Z-A Pokemon stats and abilities.
* Reviewing which Pokemon are present in Z-A.
* Adjusting evolutions, learnsets, and move compatibility.
* Checking form labels before editing related source data.

## Notes

If a species appears here but does not appear in another Z-A editor, that usually means it is not marked present for Z-A use.

Egg and reminder compatibility rows are not exposed through the Z-A TM controls.
