# Gift Pokemon Editor

Gift Pokemon edits supported scripted Pokemon gifts. This shared page covers Sword and Shield plus Scarlet and Violet; Legends Z-A has a separate [[Legends Z-A Gift Pokemon Editor]]. Each game uses its own reader and writer.

## Before You Start

Validate the selected game and a writable Output Root. Confirm the gift's source and current game-specific fields before editing.

## How To Use It

1. Open **Encounters & Pokemon Sources > Gift Pokemon**.
2. Search for a gift and select its exact record.
3. Edit the enabled species, form, level, held item, ball, move, trait, IV, or shiny fields.
4. Save and review the staged record in [[Changes and Apply]].

**Remove Gift Shiny Lock** stages eligible shiny-rule changes after confirmation.

## Game Differences

Sword and Shield can expose Dynamax level, Gigantamax state, and a special move. Scarlet and Violet can expose four move slots, Tera type, and scale. The visible controls come from the selected game's record, so a field available in one family may not appear in the other.

## Output And Safety

KM Editor stages only mapped fields and preserves the source record's other data. A successful table edit does not guarantee that a surrounding event script has no additional conditions.

## Common Problems Or Limits

- **A field is missing:** the selected game or record does not expose it safely.
- **Dialogue still describes the old gift:** update the matching entry in [[Text Viewer]].
- **The gift does not appear:** check event progression and script conditions as well as the table.

Related: [[Trade Pokemon Editor]], [[Text Viewer]], [[Sword and Shield Static Encounters|Static-Encounters-Editor]], [[Scarlet and Violet Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
