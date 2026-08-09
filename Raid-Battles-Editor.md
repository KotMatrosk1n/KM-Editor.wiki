# Raid Battles Editor

Raid Battles edits Sword and Shield Max Raid Pokemon tables and their individual encounter slots.

## Before You Start

Validate the correct game and Output Root. Similar tables can exist for both versions, so confirm the game label, table identity, and source before editing.

## How To Use It

1. Open **Encounters & Pokemon Sources > Raid Battles**.
2. Search for a den, table, species, or linked reward table.
3. Select a battle slot and edit the enabled fields.
4. Stage the slot and review it in [[Changes and Apply]].

## Example

Changing a battle slot's species and five-star probability changes which Pokemon can appear in that slot. It does not change the items awarded after the raid. Follow the linked regular and bonus table IDs into their own editors when rewards also need to change.

## Important Fields

Mapped slots can include species, form, ability roll, gender, guaranteed perfect IVs, Gigantamax state, and separate 1-star through 5-star probabilities. The inspector also shows linked regular and bonus reward tables where known.

## Raid Data Relationships

```mermaid
flowchart LR
    A["Den or encounter source"] --> B["Raid battle table"]
    B --> C["Pokemon slot and star weights"]
    B --> D["Regular reward table reference"]
    B --> E["Bonus reward table reference"]
    D --> F["Raid Rewards Editor"]
    E --> G["Raid Bonus Rewards Editor"]
```

These references explain why one battle edit can stay local while one shared reward-table edit affects many dens.

## Stored Tables

Raid battle tables are members of `romfs/bin/archive/field/resident/data_table.gfpak`. Each Pokemon slot carries five separate probability values, one for each star rank. When a star-rank column is active and touched, its slot probabilities must total 100 percent across that table.

The table stores IDs for its regular and bonus reward tables rather than embedding their rows. Coverage labels are derived by resolving those references across the den members for the selected game.

## Output And Safety

Only the selected table slot is staged. Sword and Shield tables remain version scoped, and source provenance is shown before you stage.

## Common Problems Or Limits

- **A den shows the wrong pool:** confirm the version and table source.
- **A reward did not change:** battle slots link to separate reward workflows.
- **Level, nature, or shiny controls are missing:** those are not editable fields in the current Raid Battles workflow.
- **Another trait control is missing:** that field may not exist or be safely mapped for the selected table.

Related: [[Raid Rewards Editor]], [[Raid Bonus Rewards Editor]], [[Pokemon Editor]], [[Sword and Shield Troubleshooting]]
