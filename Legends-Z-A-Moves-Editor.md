# Moves Editor

This Legends Z-A page covers battle move data from Z-A move records.

It is separate from Sword and Shield plus Scarlet and Violet move editing because Z-A stores its move data in its own table shape.

## What It Shows

* Move list with resolved move names when text is available.
* Type, category, power, accuracy, PP, priority, target, and flags.
* Stat change and secondary effect fields where mapped.
* Source file, source layer, and file state for the selected move.

```mermaid
flowchart LR
    A["Move list"] --> B["Selected move"]
    B --> C["Battle basics"]
    B --> D["Flags"]
    B --> E["Effects and stat changes"]
```

## What You Can Edit

* Type and category.
* Power, accuracy, PP, priority, and mapped numeric basics.
* Known flags, including Charge turn and Fails during Encore from their mapped Z-A fields.
* Mapped effect and stat change values.

## Save Behavior

Saving a move stages mapped field changes into the active session. Review and apply happen through [[Changes and Apply]], so move edits can be bundled with Pokemon, trainer, item, or text edits before output is written.

## Names

Move labels come from Z-A text lookup when available. Missing text falls back to a numbered move label instead of a raw hash.

## When To Use This

* Rebalancing Z-A move stats.
* Reviewing move flags.
* Editing move behavior fields that KM Editor has mapped.

## Notes

Accuracy values may include game sentinel values. KM Editor keeps the readable field label while preserving the stored value expected by the game.

Z-A move flags use their actual FlatBuffer field positions. Saving one mapped flag does not intentionally redirect the value into an adjacent property.
