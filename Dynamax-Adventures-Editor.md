# Dynamax Adventures Editor (WIP)

The Dynamax Adventures editor is currently WIP and hidden from the KM Editor sidebar. It moved into Advanced Editors during development because it does not behave like a plain RomFS table editor: Dynamax Adventures also has `exefs/main` mirrors and runtime checks that must agree with the loose table data.

This one sent us on a proper little treasure hunt. The editor can parse and stage the Adventure Pokemon table, and the backend now knows about the related ExeFS mirror data, but the game still does not reliably enter the Adventure after some replacements. Until that is solved, the visible editor stays disabled.

## Current Status

- Hidden from the desktop UI.
- Not available from Advanced Editors.
- Backend research and patching code remains parked for development.
- The editor no longer clears moves when species changes.
- All four Adventure move slots are required to be populated. A zero move slot can crash the game, so the backend rejects it.
- Species dropdowns use the Sword and Shield personal data presence flag.
- Move dropdowns use move data's `CanUseMove` flag.

## What It Shows

- Adventure Pokemon records from `romfs/bin/appli/chika/data_table/underground_exploration_poke.bin`.
- Species, form, level, ability roll, Gigantamax state, move set, guaranteed perfect IV behavior, individual IV overrides, version fields, and source provenance where mapped.
- Vanilla Pokemon snapshots for restore planning when the base table is available.

## Known Safe-Or-Required Fields

These are the fields currently treated as the meaningful Pokemon replacement surface:

- Species.
- Form.
- Level.
- Ability roll.
- Move 1.
- Move 2.
- Move 3.
- Move 4.
- Gigantamax state, only for species that can actually Gigantamax.
- Guaranteed perfect IV count.
- Attack, Defense, Sp. Atk, Sp. Def, and Speed IV overrides.

Fields that are not proven safe should not be shown as disabled controls. They should stay hidden until they are understood. The current goal is fewer buttons and fewer bad surprises.

## Findings So Far

The loose Adventure table is only part of the story. Editing `underground_exploration_poke.bin` alone can get the game through the save prompt and then into a black screen or freeze around the Dynamax Lair transition.

The game also keeps Adventure Pokemon identity mirrors in `exefs/main`. Patching those mirrors changed the failure mode, which proved the executable data matters. With mirror patches applied, some candidates stopped hard-freezing, but the player was still returned to the lobby instead of entering the Adventure. That means the mirror patch is necessary but not sufficient.

The investigated runtime path showed a `RequestSyncDelivery` chain for `gpoke` data and BCAT delivery-cache logic:

- `gpoke` is requested through sync-delivery code rather than a second obvious loose RomFS table.
- The delivery-cache scanner has modes for opening one BCAT file, opening a BCAT directory and reading entries, or enumerating delivery-cache directories.
- Cache records are shaped like named payload entries with a name, payload pointer, and length.
- The likely directory key is server `dataNo`, not simply a plain file named `gpoke`.

That does not prove the final blocker is BCAT, but it explains why the table plus ExeFS mirror patch can still fail. The Adventure transition may also be validating against delivery/session data, cached command payloads, or a runtime-generated Adventure list.

## Failure Modes Seen During Testing

- Freeze on save before the black screen.
- Save, black screen, then freeze after returning to the lobby view.
- Save, black screen, return to the NPC/lobby with no freeze, but no Adventure starts.
- Save, black screen, return to lobby, then freeze.

That last "no crash but no Adventure" version is the most suspicious one. The game accepts enough data to avoid an immediate crash, then refuses or aborts the Adventure start.

## Why It Is Hidden

The editor is hidden because a successful save is not the same thing as a successful Adventure launch. Exposing this right now would let users create output that looks valid in KM Editor and then silently bounces them back to the lobby in-game. That is not a feature, that is a prank with extra steps.

Before this can come back, the remaining runtime chain needs to be mapped well enough that KM Editor can update every required source of truth for any Pokemon replacement, not just one tested slot.

## Planned Return Criteria

- Adventure starts successfully after replacing any supported Pokemon with another supported Sword and Shield Pokemon.
- Species, form, level, ability, and all four moves are calculated from the selected Pokemon and never default to empty slots.
- Gigantamax is only offered when the selected Pokemon can use it safely.
- IV controls are shown only if they are proven not to affect the Adventure transition.
- ExeFS patches use their own reserved bytes and do not overlap Catch Cap, IV Screen, Bag Hook, Royal Candy, or Starting Items.
- Restore Vanilla Pokemon safely removes generated Adventure table output and restores/removes the DA ExeFS mirror patch without touching unrelated mods.
