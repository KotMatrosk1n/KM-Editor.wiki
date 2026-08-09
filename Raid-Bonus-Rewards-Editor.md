# Raid Bonus Rewards Editor

Raid Bonus Rewards edits the separate bonus-drop tables used by Sword and Shield Max Raids.

## Before You Start

Validate the correct game and review the table's den, species, and star coverage. Bonus tables are often shared widely.

## How To Use It

1. Open **Economy > Raid Bonus Rewards**.
2. Search for the relevant table or item.
3. Select a row and edit its enabled item or star-specific values.
4. Stage and review the row in [[Changes and Apply]].

## Example

Before changing a bonus item for a five-star column, inspect the table coverage. If several dens reference that bonus table, the edited row applies to all of them. The battle slots and regular-drop table stay unchanged.

## Technical Details

A bonus table is an independently referenced row set, not an extra column inside the regular reward table. The selected row identifies the item and supported star-specific values; staging preserves every other row in that table and every regular reward table.

Bonus rows are stored in the `nest_hole_bonus_rewards.bin` member of `romfs/bin/archive/field/resident/data_table.gfpak`. A row contains one item ID and five star-specific quantity values. The editor accepts quantities from 0 through 999; 0 disables that bonus row for that star rank.

The bonus quantity limit is an editor policy for the supported workflow, not a claim that every larger binary value would be impossible to encode. The regular drop member uses percentage values with a different 0 through 100 rule.

## Output And Safety

Only the chosen reward row is staged. KM Editor keeps bonus and regular reward domains separate so one does not silently replace the other.

## Common Problems Or Limits

- **A regular drop did not change:** use [[Raid Rewards Editor]].
- **Many dens changed at once:** the selected bonus table is shared by those dens.
- **The expected row is absent:** check the selected game and loaded output layer.

Related: [[Raid Battles Editor]], [[Raid Rewards Editor]], [[Sword and Shield Troubleshooting]]
