# Raid Rewards Editor

Raid Rewards edits the regular item-drop tables used by Sword and Shield Max Raids.

## Before You Start

Validate the correct game and inspect the table summary. One reward table can be referenced by many dens or species.

## How To Use It

1. Open **Economy > Raid Rewards**.
2. Search by table, item, den, species, or star range.
3. Select a reward row and change the enabled item or star-specific values.
4. Stage and review the row in [[Changes and Apply]].

## Example

If the table summary lists several dens, changing one row's item or star values changes that regular drop wherever the table is referenced. To limit the effect, first locate a table with the intended coverage; duplicating or redirecting tables is not part of this workflow.

## Important Behavior

The list summarizes table coverage, slot count, dens, species, and star ranges. Use that scope information before editing; a small row change can affect every raid that shares the table.

Regular drops and bonus drops are separate table families.

Technically, the encounter table stores references to reward tables. The editor resolves those references into coverage summaries so you can see the fan-out before staging. It then patches the selected reward row rather than rewriting every den that points to it.

Regular rows are stored in the `nest_hole_drop_rewards.bin` member of `romfs/bin/archive/field/resident/data_table.gfpak`. A row contains one item ID and five drop-chance values for star ranks 1 through 5. The editable chance range is 0 through 100 for each cell.

The writer replaces the selected row in that archive member and preserves the separate `nest_hole_bonus_rewards.bin` member. A value of 0 disables that row for the corresponding star rank; it does not delete the row or its values for other ranks.

## Output And Safety

KM Editor stages the selected reward row and preserves unrelated rows. Item choices and numeric values are validated against the loaded workflow.

## Common Problems Or Limits

- **Too many raids changed:** the edited table is shared; check its coverage summary.
- **The expected extra drop did not change:** it may belong to [[Raid Bonus Rewards Editor]].
- **A table is missing:** confirm the game version, output layer, and raid data source.

Related: [[Raid Battles Editor]], [[Raid Bonus Rewards Editor]], [[Sword and Shield Troubleshooting]]
