# Gift Pokemon Editor

Gift Pokemon edits supported scripted Pokemon gifts. This shared page covers Sword and Shield plus Scarlet and Violet; Legends Z-A has a separate [[Legends Z-A Gift Pokemon Editor]]. Each game uses its own reader and writer.

## Before You Start

Validate the selected game and a writable Output Root. Confirm the gift's source and current game-specific fields before editing.

## How To Use It

1. Open **Encounters & Pokemon Sources > Gift Pokemon**.
2. Search for a gift and select its exact record.
3. Edit the enabled species, form, level, held item, ball, move, trait, IV, or shiny fields.
4. Stage and review the record in [[Changes and Apply]].

**Remove Gift Shiny Lock** stages eligible shiny-rule changes after confirmation.

## Example

For a Sword and Shield gift, changing species, level, and Dynamax level updates only the mapped fields in that gift record. If its dialogue still names the original Pokemon, edit the separate message entry in [[Text Viewer]]. The event script can also keep its existing progression requirement.

## Game Differences

Sword and Shield can expose Dynamax level, Gigantamax state, and a special move. Scarlet and Violet can expose four move slots, Tera type, and scale. The visible controls come from the selected game's record, so a field available in one family may not appear in the other.

The shared screen does not imply a shared binary format. Project selection routes the draft to the matching game-family reader and writer, and the selected record determines which optional fields have real storage.

For Sword and Shield, the record source is `romfs/bin/script_event_data/add_poke.bin`. The writer uses the selected zero-based entry and patches its mapped gift fields. Message files and the event scripts that call the gift remain separate ownership domains.

## Output And Safety

KM Editor stages only mapped fields and preserves the source record's other data. A successful table edit does not guarantee that a surrounding event script has no additional conditions.

## Common Problems Or Limits

- **A field is missing:** the selected game or record does not expose it safely.
- **Dialogue still describes the old gift:** update the matching entry in [[Text Viewer]].
- **The gift does not appear:** check event progression and script conditions as well as the table.

Related: [[Trade Pokemon Editor]], [[Text Viewer]], [[Sword and Shield Static Encounters|Static-Encounters-Editor]], [[Scarlet and Violet Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
