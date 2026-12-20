# Gift Pokemon Editor

Gift Pokemon edits supported scripted Pokemon gifts. This shared page covers Sword and Shield plus Scarlet and Violet; Legends Z-A has a separate [[Legends Z-A Gift Pokemon Editor]]. Each game uses its own gift format.

## Before You Start

Validate the selected game and a writable Output Root. Confirm the gift's source and current game-specific fields before editing.

## How To Use It

1. Open **Encounters & Pokemon Sources > Gift Pokemon**.
2. Search for a gift and select its exact record.
3. Edit the enabled species, form, level, held item, ball, move, trait, IV, or shiny fields.
4. Stage and review the record in [[Changes and Apply]].

**Remove Gift Shiny Lock** stages eligible shiny-rule changes after confirmation.

## Example

For an ordinary Sword and Shield gift, changing level and Dynamax level updates its mapped record fields. Changing one of the three opening starters' species or form also synchronizes that selected starter's supported placement, cries, names, and dialogue. Other starter choices and independent Text edits remain preserved.

## Game Differences

Sword and Shield can expose Dynamax level, Gigantamax state, and a special move. Scarlet and Violet can expose four move slots, Tera type, and scale. The visible controls come from the selected game's record, so a field available in one family may not appear in the other.

The shared screen does not imply a shared binary format. Select the correct game; only fields with real storage in the selected record can be staged.

For Sword and Shield, the record source is `romfs/bin/script_event_data/add_poke.bin`. Staging patches the selected zero-based entry's mapped gift fields. Message files and event scripts remain separate ownership domains, with coordinated contributions for the supported opening starter scenes described below.

## Output And Safety

KM Editor stages only mapped fields and preserves the source record's other data. A successful table edit does not guarantee that a surrounding event script has no additional conditions.

## Common Problems Or Limits

- **A field is missing:** the selected game or record does not expose it safely.
- **Dialogue still describes the old gift:** update the matching entry in [[Text Viewer]].
- **The gift does not appear:** check event progression and script conditions as well as the table.

## Sword And Shield Starter Scenes And Restoration

Use [Royal Gift and Mystery Gift](Royal-Gift-and-Mystery-Gift) for new badge rewards or custom code gifts.

For an existing replacement, run **Sync starter scenes** on that slot, then review and apply. Check Hop's conversation after the first battle and Leon's introduction. Hop uses the new starter's name. Leon uses its name and primary type. The sync preserves custom dialogue, punctuation, line breaks, and text controls across the ten game languages.

Starter species and form changes coordinate the outdoor choice and confirmation, the rival's choice, the remaining starter, and the first return home. **Sync starter scenes** updates recognized earlier table edits without changing their selected values. The selected slots are the ownership boundary; syncing one starter does not adopt another legacy replacement. Original script instruction positions and story slots remain intact. Holding and fist bump choreography are not redesigned.

Each Sword and Shield gift has **Restore Vanilla** when one matching Base RomFS record exists. It stages a complete restoration of that gift, including stored fields outside the visible form. Recognized starter scene changes restore their linked presentation too. Other gifts and independent edits are preserved. Unused appended storage can remain after original behavior is restored, so restoration does not promise complete file byte identity.

The expanded scene plan lists its additional placement, script, and message targets. Ordinary gifts without that supported scene mapping retain separate event and dialogue ownership.

Related: [[Trade Pokemon Editor]], [[Text Viewer]], [[Sword and Shield Static Encounters|Static-Encounters-Editor]], [[Scarlet and Violet Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
