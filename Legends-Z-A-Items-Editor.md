# Legends Z-A Items Editor

Items Editor changes Z-A item records, prices, bag behavior, use effects, and machine assignments. Names and selectors use the real item IDs from the active project.

## Typical Workflow

1. Open **Items**, search by name or item ID, and select the exact record.
2. Review its current source state and choose **Start Editing**.
3. Change only the fields you intend, then save the local item draft.
4. Open **Changes** and review every affected owner. A TM move change can include item, compatibility, and icon data.
5. Apply the reviewed output and reopen Items to confirm the effective record.

## What You Can Edit

* item type, bag pocket, sort order, stack cap, and prices;
* machine move assignment and TM number on machine item records;
* mapped use flags and effects;
* healing, stat boost, experience, friendship, and EV values;
* whether the item is an evolution item.

Mapped prices include the base shop value, Mega Shard price, and Colorful Screw price where the selected row stores them. High-numbered machines remain ordinary real Z-A item records, and the machine controls use the selected item's current assignment.

**Can use on Pokemon** is a read only result derived from the item's actual effects. It is not a general purpose switch. **Evolution item** is the editable control for direct use evolution behavior.

Item type `7` identifies a Pokemon Item. Mega Stones are distinguished by the Mega Stones bag pocket, not item type alone.

## Custom Evolution Items

Enabling **Evolution item** assigns the selected item the behavior and mapping needed to work like a direct use evolution stone. The Pokemon Editor then lists that real item ID and name for Use Item evolutions.

KM Editor protects existing behavior:

* only the selected item becomes usable through this conversion;
* unrelated items remain inert;
* an item with conflicting direct use behavior is rejected instead of overwritten;
* malformed or exhausted mapping capacity fails validation without writing output;
* disabling the flag removes direct use but keeps the reserved mapping, protecting Pokemon evolutions that may still reference it.

A clean stock project has room for up to 78 safe custom mappings. Existing output, protected rows, or earlier custom mappings can reduce the remaining capacity. The validation message is the authoritative result for the active project.

```mermaid
flowchart LR
    A["Selected item row"] --> B{"Evolution item enabled?"}
    B -->|No| C["No direct-use evolution behavior"]
    B -->|Yes| D["Verified direct-use mapping"]
    D --> E["Pokemon evolution picker uses the real item ID"]
    F["Conflicting behavior or no safe capacity"] --> G["Stage is blocked"]
```

The mapping translates runtime direct-use behavior back to the real item ID shown in Pokemon evolutions. Disabling the flag removes direct use but keeps the reserved mapping so an existing evolution row does not silently point at a different item later.

## Machine Items And Prices

Machine controls are available only on machine item records. Selected TM details show the current move, verified base move, and number of compatible Pokemon rows when that ownership can be resolved safely. Manual price edits and accepted [[Dump Importer|Legends-Z-A-Dump-Importer]] rows use the same Changes review and output path.

Price and Sell price share one stored base value. Sell uses integer division: `Sell = floor(Price / 2)`. Odd Price values are valid.

For example, setting Price to `3001` projects Sell price as `1500`. Setting Sell price to a changed `900` projects Price as `1800`, because the Sell view cannot encode odd parity. If the displayed Sell already equals the imported Sell-only value, the unchanged cell is skipped and preserves the current Price. A dump row that supplies both columns must satisfy `SellPrice = floor(Price / 2)`.

The **TM number** control manages the visible number, stored sort number, and machine index as one assignment. The sort number matches the displayed TM number, while the machine index remains one less. Choosing a number already owned by another TM stages a reciprocal swap. It does not change either item's identity, taught move, or name resources.

Every supported TM number must have exactly one owner after staging. A project with duplicate, missing, or out-of-range assignments can be repaired only when the complete staged result restores one unique owner for every number.

Changing the move taught by a physical TM migrates Pokemon compatibility references in place without resizing or reordering the compatibility data. The item's disc icon is synchronized to the taught move's type in the same reviewed output. Ambiguous TM ownership or incompatible source data blocks output instead of guessing. This move migration is separate from the **TM number** control and does not change the item's identity or name resources.

### TM Ownership Model

```mermaid
flowchart TD
    A["Physical TM item"] --> B["Taught move ID"]
    A --> C["Displayed TM number and sort number"]
    B --> D["Pokemon compatibility references"]
    B --> E["Disc icon from runtime move type"]
    C --> F["Reciprocal number swap when occupied"]
    D --> G["One reviewed multi-owner output"]
    E --> G
    B --> G
```

These are two different edits:

* Choosing another **TM number** exchanges numbering ownership with the item that currently owns that number. It leaves both taught moves and both item identities unchanged.
* Choosing another **taught move** keeps the selected item identity, replaces compatible move references in their existing positions, and updates the disc icon. It does not renumber the TM.

For example, assigning number 25 to the item currently numbered 12 makes the former number-25 owner take 12. Assigning a different taught move to that same item is a separate staged operation with separate compatibility checks.

## TM162 Bug Buzz Test Extension

Eligible source layouts expose one KM-owned `TM162 Bug Buzz` record for item ID 2222 and move 405. This is an intentional test extension, not a correction to the retail 1 through 160 TM table. The projected record is read only until an edit, Pokemon compatibility change, or Shops lineup actually requires it.

KM Editor offers the extension only when the source proves unique item IDs, the complete 1 through 160 TM ownership permutation, the expected TM161 template, and no existing claim on item 2222, internal name `WAZAMASIN162`, TM number 162, or Bug Buzz. A foreign or future row keeps its own identity and suppresses KM provisioning instead of being overwritten.

The first accepted Items edit materializes one new row with locked item type, pocket, taught move, TM number, machine index, internal name, and icon. Editable values such as price can then follow the normal Items workflow. Legacy TM recovery remains authoritative and must be applied first when the project reports that requirement.

## Revert A Selected Item To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage the complete verified base record for the selected item, including values that are visible but not individually editable.

For a physical TM, restoration also returns Pokemon compatibility to the exact verified base positions and restores the canonical elemental disc icon after checking Pokemon species and form identity. Unrelated compatibility positions and unrelated pending edits remain unchanged.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected item first. An item that cannot be matched safely to one exact verified base row is blocked with a diagnostic.

If unrelated items suddenly target Pokemon, or a converted item says it will have no effect, stop and follow the item recovery steps in troubleshooting before producing more output.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Dump Importer|Legends-Z-A-Dump-Importer]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
