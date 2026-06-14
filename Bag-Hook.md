# Bag Hook

Bag Hook is the shared startup item hook for Sword and Shield projects. It is listed under Hooks because it is not a normal data table editor. It modifies the Bag event AMX script so other editors can safely claim startup item grant slots without each one installing its own incompatible hook.

Bag Hook grants nothing by itself. Installing it creates an empty, disabled 20-slot grant bank. Royal Candy and Starting Items then write payload into specific slots.

## Target File

Bag Hook edits:

`romfs/bin/script/amx/main_event_0020.amx`

This is a compact Pawn AMX script in the RomFS. KM Editor decodes the compact AMX, validates the expected vanilla shape, inserts a new procedure, retargets the known Bag event grant call site, and then writes a compact AMX back out to the LayeredFS output root.

The base RomFS file is not modified.

## Slot Layout

Bag Hook V2 creates 20 slots.

```mermaid
flowchart LR
    A["Bag Hook V2 slot bank"] --> B["Slot 1"]
    A --> C["Slots 2 through 20"]
    B --> D["Royal Candy"]
    C --> E["Starting Items"]
    D --> F["Startup AddItem payload"]
    E --> F
```

| Slot range | Reserved for | Rule |
| --- | --- | --- |
| Slot 1 | Royal Candy | Only Royal Candy item 1128 may claim it. |
| Slots 2-20 | Starting Items | Starting Items can use these slots for startup grants chosen by the user. |

Each slot has a status:

- `empty`: disabled no op slot.
- `occupied`: active grant slot with item id and quantity.
- `conflict`: cells do not match a known empty or active Bag Hook V2 slot shape.
- `unavailable`: Bag Hook is not installed or a legacy hook is present.

The UI shows the slot number, status, item id/name, quantity, owner, reservation, and source provenance.

## AMX Procedure Shape

Internally, Bag Hook V2 appends a procedure to the AMX code section. The procedure is intentionally regular so KM Editor can recognize it later:

- One procedure header cell.
- 20 slots.
- 5 cells per slot.
- A two cell no op return trailer.

That means the executable procedure is 103 AMX cells total:

- `PROC`
- 100 slot cells
- `ZERO.pri`
- `RETN`

The Bag Hook identity marker is not executable code. KM Editor stores it in AMX data at the end of the heap/data region, immediately before `HEA`. This matters because the marker values are signatures, not opcodes; placing them inside the code section would make the script VM read signature data as instructions.

The marker block identifies the structure as Bag Hook V2:

- `SWSH_BAG`
- `_HOOK_V2`
- slot count: `20`
- slot width: `5`
- native index used for AddItem dispatch.

An empty slot is five `zero.pri` cells. This is deliberately inert and makes an installed Bag Hook do nothing until another editor claims a slot.

An active slot has the AddItem shape:

1. Push quantity.
2. Push item id.
3. `SYSREQ.N`.
4. AddItem native index.
5. Parameter byte count.

KM Editor validates that active slots match this shape before trusting them.

## Install Flow

When installing Bag Hook, KM Editor:

1. Opens the project file graph and resolves `main_event_0020.amx` from the current source layer.
2. Decodes the compact AMX and confirms 64-bit cells.
3. Verifies the expected vanilla grant call site and original no op grant procedure.
4. Appends the empty Bag Hook V2 procedure.
5. Appends the Bag Hook V2 marker to AMX data, outside the executable code section.
6. Retargets the Bag event no op caller to the new procedure.
7. Updates the duplicated native entry used by the grant path so the hook can call AddItem.
8. Rebuilds compact AMX output and verifies the expanded memory round trip.
9. Writes only the generated LayeredFS output file.

If Bag Hook is already installed as V2, install is idempotent. If KM Editor sees Bag Hook V2 with the old code section marker layout, it reports a repairable state and migrates the marker into AMX data while preserving the slot bank. If KM Editor sees a legacy one item grant, it identifies it as legacy and asks you to reinstall Bag Hook V2 before managing shared slots.

## Dependency Behavior

Bag Hook is required before:

- [[Royal Candy]] can stage or install.
- [[Starting Items]] can stage or install.

It is not required by [[Catch Cap Editor]], [[Gym Uniform Removal]], or [[IV Screen]].

Royal Candy and Starting Items do not install Bag Hook automatically. That separation is important: Bag Hook is the shared dependency, and the dependent editors only write their reserved payload.

## Save File Warning

Bag Hook uninstall is designed to understand ownership and stay safe around unrelated LayeredFS output. Even so, it is highly recommended that players do not uninstall Bag Hook on a current save file, especially if that save has already loaded Royal Candy or Starting Items grants. Treat Bag Hook as an install and keep dependency for active playthroughs, and keep a save backup before any hook cleanup.

## Uninstall Flow

Bag Hook uninstall is a cascading dependency removal because Royal Candy and Starting Items cannot function without the Bag Hook slot bank.

When uninstalling Bag Hook, KM Editor removes:

- The generated Bag Hook AMX output.
- Starting Items grants that depend on Bag Hook slots 2-20.
- Royal Candy's Bag Hook slot 1 dependency.

For `exefs/main`, Bag Hook uninstall is careful:

- ExeFS regions owned by Royal Candy are restored from base.
- If [[Catch Cap Editor]] or [[IV Screen]] is installed in the same generated `exefs/main`, the file is kept and those hooks remain installed.
- [[Gym Uniform Removal]] uses a separate build-ID IPS32 file and is not removed by Bag Hook cleanup.
- If Royal Candy was the only generated ExeFS hook, the generated `exefs/main` is deleted and the project falls back to base ExeFS.

Bag Hook uninstall does not delete RomFS files just because Royal Candy knows how to use those paths. Files such as `item.dat`, `item_hash_to_index.dat`, `shop_data.bin`, `data_table.gfpak`, and `placement.gfpak` can contain unrelated user edits, so Bag Hook cleanup preserves them unless KM Editor can prove exactly which row or payload it owns.

## What Bag Hook Does Not Do

Bag Hook does not:

- Add Royal Candy.
- Add Starting Items.
- Change item data.
- Change item text.
- Modify `exefs/main`.
- Grant any item on its own.

It is a routing and reservation layer. Think of it as the shared outlet; Royal Candy and Starting Items are what plug into it.

For Royal Candy specifically, Bag Hook slot 1 only performs the startup AddItem grant. The Royal Candy editor owns the separate `item.dat` work that makes item id `1128` resolve to a usable Royal Candy record, plus the exact preservation handling for `item_hash_to_index.dat`.

## Troubleshooting

If Bag Hook is blocked:

- Confirm the project has a readable base RomFS.
- Confirm `romfs/bin/script/amx/main_event_0020.amx` exists.
- Check whether another mod already changed the same Bag event call site.
- If the editor reports `Repair needed`, stage/apply Bag Hook repair or apply a dependent Royal Candy/Starting Items slot update. KM Editor will move the old code section marker into AMX data without changing occupied slots.
- If the editor reports a legacy one item grant, reinstall Bag Hook V2 so KM Editor can manage the full 20 slot bank.

If a slot is marked conflict, KM Editor is refusing to guess. That means the slot cells are neither a disabled no op slot nor the known AddItem shape.
