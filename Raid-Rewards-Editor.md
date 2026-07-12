# Raid Rewards Editor

Raid Rewards edits the regular item-drop tables used by Sword and Shield Max Raids.

## Before You Start

Validate the correct game and inspect the table summary. One reward table can be referenced by many dens or species.

## How To Use It

1. Open **Economy > Raid Rewards**.
2. Search by table, item, den, species, or star range.
3. Select a reward row and change the enabled item or star-specific values.
4. Save and review the staged row in [[Changes and Apply]].

## Important Behavior

The list summarizes table coverage, slot count, dens, species, and star ranges. Use that scope information before editing; a small row change can affect every raid that shares the table.

Regular drops and bonus drops are separate table families.

## Output And Safety

KM Editor stages the selected reward row and preserves unrelated rows. Item choices and numeric values are validated against the loaded workflow.

## Common Problems Or Limits

- **Too many raids changed:** the edited table is shared; check its coverage summary.
- **The expected extra drop did not change:** it may belong to [[Raid Bonus Rewards Editor]].
- **A table is missing:** confirm the game version, output layer, and raid data source.

Related: [[Raid Battles Editor]], [[Raid Bonus Rewards Editor]], [[Sword and Shield Troubleshooting]]
