# Rental Pokemon Editor (WIP)

The Rental Pokemon editor is currently WIP and hidden from the KM Editor sidebar. The backend parser and workflow work still exist, but the visible editor is disabled until the fixed Pokemon source workflows finish the same safety pass as gifts, trades, static encounters, trainers, and raids.

That is less exciting than a shiny new button, but it is much better than handing users a sharp object with a friendly label on it.

## Current Status

- Hidden from the desktop UI.
- Not available from Encounters and Pokemon Sources.
- Backend workflow code remains parked for future repair.
- Species dropdowns now use the Sword and Shield personal data presence flag so out-of-game Pokemon are not offered.
- Move dropdowns now use move data's `CanUseMove` flag so unusable or placeholder move names are not offered.
- Existing records can still be inspected by backend tests and development tooling, but this is not a user-facing editor right now.

## What It Shows

- Rental Pokemon records from `romfs/bin/script_event_data/rental.bin`.
- Species, form, level, held item, ball item, ability, nature, gender, trainer id, moves, EVs, IVs, and source provenance where mapped.
- Fixed IV summaries and move summaries for each rental record.

## What You Can Edit

Nothing through the public UI at the moment. The page is intentionally hidden until the workflow is safe enough to expose again.

The parked backend model supports the usual Pokemon instance fields:

- Species, form, and level.
- Held item and ball item.
- Ability, nature, gender, and trainer id.
- Four move slots.
- EVs and IVs.

## Findings So Far

- Rental data is a normal RomFS table rather than an ExeFS hook workflow.
- It still needs the same legality guardrails as the other Pokemon source editors. Species should come from Pokemon that exist in Sword and Shield, and move choices should come from moves whose `CanUseMove` flag is true.
- Zero or placeholder move selections are risky in fixed Pokemon records. Optional move fields can keep `000 None` only when the underlying table treats zero as "no move."
- The workflow should stay hidden until edit/apply validation is boring in the good way.

## Why It Is Hidden

Rental Pokemon are easy to make look editable before the runtime safety story is fully nailed down. KM Editor is keeping the page WIP so users do not spend time building rental sets that may still need a different validation rule later.

When it comes back, it should use the normal staged flow:

1. Open Rental Pokemon.
2. Edit a record.
3. Save into the active session.
4. Review in [[Changes and Apply]].
5. Apply to LayeredFS output.
