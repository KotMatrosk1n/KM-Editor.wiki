# Starting Items

Starting Items adds up to 19 Sword and Shield startup item grants through [[Bag Hook]] slots 2 through 20. Slot 1 is reserved for [[Royal Candy]].

## Before You Start

Install or repair Bag Hook first and keep a save backup. Clearing a grant later does not remove items already received by a save.

## How To Use It

1. Open **Advanced Editors > Starting Items**.
2. Choose an item and quantity for any of slots 2 through 20.
3. Stage the grants, review the plan, and apply it.

Unselected slots stay disabled. Key-item quantities are fixed at 1.

## Output And Safety

Starting Items edits only its managed cells in `romfs/bin/script/amx/main_event_0020.amx`. It never writes Royal Candy slot 1.

To remove a grant, set that Starting Items slot to no item and apply the slot update. Removing Bag Hook removes the slot bank and therefore its dependent grants.

## Common Problems Or Limits

- **The editor is blocked:** install Bag Hook first.
- **A slot reports conflict:** its cells do not match the supported empty or item-grant shape.
- **An item was not granted:** confirm the active output script contains the occupied slot.
- **Clearing a slot did not remove inventory:** expected; the save already received the item.

Related: [[Bag Hook]], [[Royal Candy]], [[Sword and Shield Troubleshooting]]
