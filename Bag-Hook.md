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

| Slot state | Meaning |
| --- | --- |
| Empty | Five disabled cells; the slot performs no action. |
| Occupied | A recognized item ID, quantity, and item-grant call shape. |
| Conflict | The five cells do not match either supported shape. |
| Unavailable | The current script does not contain a usable V2 slot bank. |

```mermaid
flowchart LR
    A["Bag Hook slot bank"] --> B["Slot 1"]
    A --> C["Slots 2 through 20"]
    B --> D["Royal Candy"]
    C --> E["Starting Items"]
    D --> F["Startup item-grant script"]
    E --> F
```

## How To Use It

1. Open **Hooks > Bag Hook**.
2. Review the detected status and slot ownership.
3. Stage Install or Repair, review the plan, and apply it.
4. Configure Royal Candy or Starting Items in their own editors.

Legacy one-item output must be migrated to the current managed slot bank before dependent editors can use it.

## Example

Suppose Royal Candy owns slot 1 and Starting Items owns slots 2 and 3. Changing slot 2 does not rewrite slot 1 or slot 3. Clearing slot 3 disables that grant, but it cannot remove an item that an existing save already received.

Technically, each slot is a known group of cells inside the same AMX event script. Install, repair, and uninstall compare those cells with supported shapes before changing them. This is why an unfamiliar slot becomes a conflict instead of being silently replaced.

## AMX Layout

Bag Hook decodes the compact 64-bit-cell AMX, appends one regular procedure, and retargets the known Bag event call to it. The procedure contains 103 cells:

| Part | Cells |
| --- | ---: |
| Procedure header | 1 |
| 20 slots at 5 cells each | 100 |
| Disabled return trailer | 2 |

An empty slot is five `zero.pri` cells. An occupied slot stores the quantity and item ID, then the `SYSREQ.N` item-grant call, native index, and parameter byte count. The `SWSH_BAG` and `_HOOK_V2` identity marker is stored in AMX data immediately before `HEA`, not among executable opcodes.

That separation gives the hook three independently checkable parts: the caller route proves where execution enters, the regular slot cells prove payload ownership, and the data marker proves the V2 structure. A repairable older V2 layout can move its marker out of code while preserving occupied slots. A legacy one-item hook cannot be treated as a 20-slot bank and must be migrated first.

## Output And Safety

The clean Base RomFS is never modified. Install and repair preserve recognized occupied slots. Uninstall cascades through Bag Hook-owned dependencies, but preserves unrelated RomFS files and independent supported ExeFS features.

Uninstall removes the shared bank, so it also removes the Bag Hook payload used by Royal Candy and Starting Items. It can restore Royal Candy-owned executable ranges when that dependency is removed, but it keeps independent executable owners and unrelated RomFS rows or files.

Bag Hook does not edit item records, text, shops, or `exefs/main`, and it does not add an item until a dependent editor claims a slot.

## Common Problems Or Limits

- **A dependent editor is blocked:** install or repair Bag Hook first.
- **A slot says conflict:** another edit changed the managed cells to an unknown shape.
- **An item was not granted:** confirm the dependent editor owns an active slot and that the output script is loading.
- **You want to remove it mid-save:** back up first; startup grants may already have affected inventory.

Related: [[Royal Candy]], [[Starting Items]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
