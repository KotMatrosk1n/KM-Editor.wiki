# Moves Editor

This Scarlet and Violet page covers move records, core battle values, targets, hit data, secondary effects, stat changes, and move flags.

It uses Scarlet and Violet move data directly, while [[Moves Editor]] remains the Sword and Shield move page.

## What It Shows

* Move list with ID, English name, type, category, power, accuracy, PP, priority, and source layer.
* Selected move details and source provenance.
* Grouped edit fields for core stats, targeting, hit counts, infliction data, recoil or drain, healing behavior, stat changes, and flags.
* A full-width flags grid so the longer Scarlet and Violet flag set is easier to scan.

```mermaid
flowchart LR
    A["Move row"] --> B["Core stats"]
    A --> C["Targeting and hits"]
    A --> D["Effects"]
    A --> E["Stat changes"]
    A --> F["Flags"]
```

## What You Can Edit

* Type, category, power, accuracy, PP, priority, and critical stage.
* Targeting and hit count fields.
* Inflicted condition, inflict chance, inflict turn fields, flinch chance, effect sequence, recoil or drain, and healing behavior.
* Up to three stat change entries, including unused signed stat slots where Scarlet and Violet store `-1`.
* Mapped boolean move flags such as contact, Protect interaction, reflectable, sound, dance, slicing, wind, and related move behavior flags.

## Save Behavior

Saving a move stages changed fields into the active session. Review and apply happen through [[Changes and Apply]], so move edits can be bundled with Pokemon, item, trainer, or text edits before output is written.

## When To Use This

* Rebalancing Scarlet and Violet move power, PP, accuracy, and priority.
* Changing move type, category, or target behavior.
* Tuning status effects, flinch, recoil, drain, healing, and stat changes.
* Reviewing move flags without routing through the Sword and Shield move editor.

## Notes

Scarlet and Violet can store `-1` in unused stat selector slots. KM Editor shows that as an unused raw value and preserves it instead of forcing the slot to `None`.

Move descriptions live in text data. Use [[Text Viewer]] when the move behavior and displayed text both need to match.
