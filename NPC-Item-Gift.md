# NPC Item Gift

NPC Item Gift changes confirmed fixed item and quantity grants and Mum's starting pocket money in mapped Sword and Shield event scripts. It is for known script calls, not every reward system in the game.

## Before You Start

Validate a writable Sword or Shield project. Confirm the NPC, gift instance, version label, and source script before editing.

## How To Use It

1. Open **Advanced Editors > NPC Item Gift**.
2. Choose an NPC or reward group.
3. Edit the item and quantity for its mapped gifts, or the Amount field for Mum's pocket money.
4. Stage that NPC, review its dedicated plan, and apply it before switching to another NPC.

Use **Restore NPC Default** to return a mapped gift to its known vanilla item and amount.

## Gym Leader rewards

Apply [Dynamic Gym Leaders](Dynamic-Gym-Leaders) with **Player choice** first to list Bea, Allister, Gordie, and Melony in both games. You can then assign each leader a different item and quantity. Returning to **Original leaders** hides the other game's leaders and keeps all four assignments.

## Example

For Leon's mapped starter-dependent reward, choose the desired supported item mapping in that one reward group and stage it before selecting another NPC. KM Editor updates the confirmed grant cells for the grouped branches; it does not treat the branches as unrelated free-form script edits.

## Important Behavior

KM Editor patches only confirmed item, quantity, and required companion cells around known item-grant calls. It does not rebuild the whole AMX script.

The item picker excludes `None`, placeholders, unusable entries, and reserved Royal Candy ownership. Version-exclusive leaders are shown only on the appropriate game route. Leon's starter-based held-item reward is treated as one mapped reward with multiple item choices, not three unrelated gifts.

## Mum's Starting Money

Choose Mum's Postwick pocket money entry and enter a whole Amount from 0 through 9,999,999. The original amount is 30,000. Zero adds nothing; Restore gift default returns to 30,000. This entry has no item selector and remains separate from Mum's Poke Ball gift.

The amount is added when the event runs, with the resulting balance capped at 9,999,999. It is not a direct save balance edit. For example, an Amount of 10,000 requests an addition of 10,000; it does not set an existing balance to 10,000 or replay an event that already completed.

The owned value is the packed constant at decoded code cell 4813 in `romfs/bin/script/amx/main_event_0180.amx`. The surrounding call forwards it to `AddPocketMoney_`. The writer verifies the instruction, call and native shape, changes only that operand and preserves other script edits, including the separate item gift cells. These are decoded AMX cells, not offsets for a raw byte replacement. No executable or dialogue edit is needed.

## Output And Safety

Only one NPC or reward group can be staged at a time. Nearby unrelated script cells remain unchanged. Restoring a gift also touches only its owned cells.

The raw Trainer `Gift` field is not the source of these fixed rewards.

## Technical Boundary

```mermaid
flowchart LR
    A["Mapped NPC reward"] --> B["Known AMX item-grant call"]
    B --> C["Owned item and quantity cells"]
    C --> D["Targeted script patch"]
    E["Trainer table Gift field"] -.->|not this workflow| D
```

The companion-cell checks matter because an item ID found near a grant call is not enough to prove ownership. The surrounding supported shape is what lets the editor distinguish a safe mapped reward from an unrelated script value.

## Stored AMX Change

The editor does not decompile and rebuild a whole event. It resolves a mapped item-grant call and changes the constants that feed it. Conceptually, a supported grant looks like this:

```text
Before: push quantity 1, push item ID 337, call item-grant native
After:  push quantity 5, push item ID 50,  call item-grant native
```

The call target, control flow, and unrelated cells remain unchanged. Some main-event rewards also have explicitly mapped companion result or helper cells; those are part of that gift's owned slice and change with the direct constants.

AMX constants can use packed instruction forms, so ownership is based on decoded cells rather than a blind byte search for the old item number. The writer re-encodes the supported value while preserving the surrounding opcode shape.

Several mapped NPCs can share one AMX file. Staging one NPC at a time limits the requested plan to that NPC's known cells. Restoring one gift copies its mapped vanilla values and does not restore another gift merely because both live in the same script.

## Common Problems Or Limits

- **A reward is not listed:** dynamic, table-driven, facility, daily, clothing, card, bike, heal, Pokemon, or story-state rewards need separate decoded workflows.
- **The NPC gives the old item:** confirm the correct script and Output Root are loading.
- **Staging is blocked:** the mapped cells no longer match a supported script shape.

Related: [[Trainers Editor]], [[Bag Hook]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
