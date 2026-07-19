# Raid Battles Editor

Raid Battles edits Sword and Shield Max Raid Pokemon tables and their individual encounter slots.

## Before You Start

Validate the correct game and Output Root. Similar tables can exist for both versions, so confirm the game label, table identity, and source before editing.

## How To Use It

1. Open **Encounters & Pokemon Sources > Raid Battles**.
2. Search for a den, table, species, or linked reward table.
3. Select a battle slot and edit the enabled fields.
4. Stage the slot and review it in [[Changes and Apply]].

## Important Fields

Mapped slots can include species, form, ability roll, gender, guaranteed perfect IVs, Gigantamax state, and separate 1-star through 5-star probabilities. The inspector also shows linked regular and bonus reward tables where known.

## Output And Safety

Only the selected table slot is staged. Sword and Shield tables remain version scoped, and source provenance is shown before you stage.

## Common Problems Or Limits

- **A den shows the wrong pool:** confirm the version and table source.
- **A reward did not change:** battle slots link to separate reward workflows.
- **Level, nature, or shiny controls are missing:** those are not editable fields in the current Raid Battles workflow.
- **Another trait control is missing:** that field may not exist or be safely mapped for the selected table.

Related: [[Raid Rewards Editor]], [[Raid Bonus Rewards Editor]], [[Pokemon Editor]], [[Sword and Shield Troubleshooting]]
