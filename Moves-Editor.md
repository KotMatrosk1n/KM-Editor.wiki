# Moves Editor

The Sword and Shield Moves editor changes move data such as type, category, power, accuracy, PP, targeting, hit behavior, secondary effects, and flags.

## Before You Start

Validate a writable Sword or Shield project. Plan any matching description change separately in [[Text Viewer]].

## How To Use It

1. Open **Editors > Moves** and search for a move.
2. Select it and review the grouped fields and source.
3. Edit the enabled values, then stage the move.
4. Review the staged update in [[Changes and Apply]].

## Important Fields

Mapped records can include type, category, power, accuracy, PP, priority, critical stage, Max Move power, target, hit count, recoil, healing, flinch, status or effect data, stat changes, and boolean behavior flags.

Not every numeric combination is sensible in battle. KM Editor validates storage ranges, but it cannot balance the move for you.

## Output And Safety

Only changed fields are staged. Other moves and untouched fields remain unchanged in the generated output.

## Common Problems Or Limits

- **The description is now wrong:** move text is separate data; edit it in [[Text Viewer]].
- **A move option is missing elsewhere:** unusable or placeholder moves are intentionally excluded from supported selectors.
- **A field is locked:** the field is not safely mapped for that record.

Related: [[Pokemon Editor]], [[Trainers Editor]], [[Text Viewer]], [[Sword and Shield Troubleshooting]]
