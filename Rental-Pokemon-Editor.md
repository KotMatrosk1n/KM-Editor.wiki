# Rental Pokemon Editor

Rental Pokemon edits the Sword and Shield rental records stored in `romfs/bin/script_event_data/rental.bin`. The editor shows each record's current Pokemon, level, IVs, EVs, moves, and source before anything is staged.

## Before You Start

- Select Pokemon Sword or Pokemon Shield.
- Configure readable Base RomFS and Base ExeFS paths.
- Configure a separate writable Output Root, then validate the project.

Rental Pokemon opens through the supported desktop workflow only after Base RomFS, Base ExeFS, and a writable Output Root validate. KM Editor reads an existing Output Root override when one is present; otherwise it reads the clean base file.

## How To Use It

1. Open **Workflows**, search for **Rental Pokemon**, and choose **Open Rentals**.
2. Search the loaded records by index, Pokemon, level, item, move, ability, nature, gender, IV or EV value, identifier, or source file.
3. Select the exact rental record and review its data file, source layer, file state, identifiers, and current values.
4. Choose **Start Editing**, change the supported fields, and choose **Stage**. Staging does not write a file.
5. Open **Changes**, review the grouped Rental Pokemon edits, and choose **Review** to create the one-file change plan.
6. Confirm the target and diagnostics, then choose **Apply**. The completed result lists the generated file.

## Example

To turn one rental into a level 50 support Pokemon, select its exact record, choose a legal species and form, set the level, moves, ability, and EV spread, then stage it. If the six EVs would exceed 510, the draft cannot be staged. Other rental records remain unchanged.

## Editable Fields

The current editor exposes:

- Species, form, level, and Trainer ID.
- Held item, Ball item, ability slot, nature, and gender.
- Four move slots.
- HP, Attack, Defense, Special Attack, Special Defense, and Speed EVs.
- An IV preset plus individual HP, Attack, Defense, Special Attack, Special Defense, and Speed IVs when **Custom** is selected.

Species choices are limited to Pokemon present in Sword and Shield data, and species or form changes are checked against the loaded personal table. Move choices use the game's usable move data. Ability choices follow the selected species and form.

## Record Model

```mermaid
flowchart LR
    A["Selected rental index"] --> B["Identity and level"]
    A --> C["Held item, Ball, ability, nature, and gender"]
    A --> D["Four move slots"]
    A --> E["Six IVs and six EVs"]
    B --> F["One staged record delta"]
    C --> F
    D --> F
    E --> F
    F --> G["Generated rental.bin"]
```

The editor preserves the record's identifiers and hashes. Species or form selection changes mapped Pokemon fields; it does not re-key the record or rewrite references in other files.

## IV And EV Rules

Individual IVs are fixed values from 0 through 31. The preset can set all six IVs to 0 or all six to 31; choose **Custom** to edit the six values independently.

Each EV is limited to 0 through 252, and all six EVs together are limited to 510. KM Editor constrains staged values to the remaining EV budget. Levels are limited to 1 through 100.

## Provenance And Output Safety

The record list and inspector identify the relative data file, whether the active source came from the Base or Layered output, and the file state. A staged edit retains that provenance. If the source layer or source contents change before apply, KM Editor rejects the stale edit or reviewed plan and asks you to review it again.

Apply writes only the generated `rental.bin` under the configured Output Root. The target must remain inside that root. KM Editor writes and verifies a temporary file before replacing the output target, so a failed temporary write does not replace the existing output. Clean Base RomFS and Base ExeFS files are not modified.

## Common Problems Or Limits

- **The workflow is unavailable or hidden:** validate Base RomFS, Base ExeFS, and a writable Output Root.
- **No records load:** confirm that the selected Sword or Shield project contains a supported `rental.bin`.
- **Names appear as numeric fallbacks:** the matching game message tables were missing or could not be decoded.
- **An identity or move change does not update related behavior:** the editor updates only `rental.bin`. Linked rental-team and script references are not rewritten and must be reviewed separately.
- **Hash identifiers do not change:** the editor displays and preserves the record's existing hashes; they are not editable fields.
- **You need to add or remove a rental record:** the current workflow edits existing mapped records only. It does not create or delete records.
- **Apply says the plan is stale:** reload the workflow, stage the edit against the current source, and review the plan again.

Related: [[Changes and Apply]], [[Sword and Shield Overview]], [[Dynamax Adventures]], [[Sword and Shield Troubleshooting]]
