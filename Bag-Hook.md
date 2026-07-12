# Bag Hook

Bag Hook is the shared Sword and Shield startup-item foundation used by [[Royal Candy]] and [[Starting Items]]. Installing it creates a managed item-grant slot bank; it grants nothing by itself.

## Before You Start

Validate a writable Sword or Shield project and keep a save backup. Treat Bag Hook and its dependent startup grants as install-and-keep features for an active playthrough.

## Slot Ownership

Bag Hook edits `romfs/bin/script/amx/main_event_0020.amx` and provides 20 managed slots:

| Slots | Owner |
| --- | --- |
| 1 | Royal Candy |
| 2 through 20 | Starting Items |

Each slot must match either the known disabled shape or the supported item-grant shape. KM Editor reports a conflict rather than guessing when the cells are unfamiliar.

## How To Use It

1. Open **Hooks > Bag Hook**.
2. Review the detected status and slot ownership.
3. Stage Install or Repair, review the plan, and apply it.
4. Configure Royal Candy or Starting Items in their own editors.

Legacy one-item output must be migrated to the current managed slot bank before dependent editors can use it.

## Output And Safety

The clean Base RomFS is never modified. Install and repair preserve recognized occupied slots. Uninstall cascades through Bag Hook-owned dependencies, but preserves unrelated RomFS files and independent supported ExeFS features.

Bag Hook does not edit item records, text, shops, or `exefs/main`, and it does not add an item until a dependent editor claims a slot.

## Common Problems Or Limits

- **A dependent editor is blocked:** install or repair Bag Hook first.
- **A slot says conflict:** another edit changed the managed cells to an unknown shape.
- **An item was not granted:** confirm the dependent editor owns an active slot and that the output script is loading.
- **You want to remove it mid-save:** back up first; startup grants may already have affected inventory.

Related: [[Royal Candy]], [[Starting Items]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
