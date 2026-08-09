# Starting Items

Starting Items adds up to 19 Sword and Shield startup item grants through [[Bag Hook]] slots 2 through 20. Slot 1 is reserved for [[Royal Candy]].

## Before You Start

Install or repair Bag Hook first and keep a save backup. Clearing a grant later does not remove items already received by a save.

## How To Use It

1. Open **Advanced Editors > Starting Items**.
2. Choose an item and quantity for any of slots 2 through 20.
3. Stage the grants, review the plan, and apply it.

Unselected slots stay disabled. Key-item quantities are fixed at 1.

## Example

Set slot 2 to a supported item with quantity 10 and leave slot 3 empty. The mapped startup event uses the known grant shape for slot 2 and skips the disabled shape for slot 3. Changing slot 2 later changes future startup execution; it does not subtract or replace items already recorded in a save.

## Technical Details

Each Starting Items entry owns one known cell group in `main_event_0020.amx`. The item and quantity are validated together, and the editor will only transform a recognized disabled slot or supported item-grant slot. Slot 1 is outside this workflow even though it lives in the same script bank.

Normal item quantities range from 1 through 999. Key-item quantities are normalized to 1 because those items are not represented as ordinary stackable grants. Selecting no item writes the five-cell disabled slot shape; it does not write item ID 0 into an active call.

Starting Items can work through a repairable Bag Hook V2 state. Apply first moves the older marker into AMX data while preserving all recognized slot payload, then writes the reviewed slots 2 through 20. A damaged slot is different: unknown cells cannot be repaired by inferring an item and quantity, so that slot blocks the update.

The writer verifies slot 1 before and after output. Its status, item ID, and quantity must remain identical, which gives Royal Candy preservation a concrete check rather than relying only on the requested slot range.

## Output And Safety

Starting Items edits only its managed cells in `romfs/bin/script/amx/main_event_0020.amx`. It never writes Royal Candy slot 1.

To remove a grant, set that Starting Items slot to no item and apply the slot update. Removing Bag Hook removes the slot bank and therefore its dependent grants.

## Common Problems Or Limits

- **The editor is blocked:** install Bag Hook first.
- **A slot reports conflict:** its cells do not match the supported empty or item-grant shape.
- **An item was not granted:** confirm the active output script contains the occupied slot.
- **Clearing a slot did not remove inventory:** expected; the save already received the item.

Related: [[Bag Hook]], [[Royal Candy]], [[Sword and Shield Troubleshooting]]
