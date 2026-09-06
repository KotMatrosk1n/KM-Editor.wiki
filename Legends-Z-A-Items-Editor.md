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
* machine move assignment and, for ordinary physical machines, TM number;
* mapped use flags and effects;
* healing, stat boost, experience, friendship, and EV values;
* whether the item is an evolution item.

Mapped prices include the base shop value, Mega Shard price, and Colorful Screw price where the selected row stores them. Physical and projected machine slots use the selected item's current assignment. Ordinary physical machines and KM-owned extensions follow the separate numbering and materialization rules below.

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

For ordinary physical machines, the **TM number** control manages the visible number, stored sort number, and machine index as one assignment. The sort number matches the displayed TM number, while the machine index remains one less. Choosing a number already owned by another TM stages a reciprocal swap. It does not change either item's identity, taught move, or name resources.

Physical TM1 through TM160 must remain one exact one-to-one numbering permutation. Materialized KM-owned extensions keep their fixed TM162 through TM201 number and machine-index identity and cannot be renumbered. A project with duplicate, missing, or out-of-range ordinary assignments can be repaired only when the complete staged result restores one unique owner for every base number.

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

**Show Unused Items** remains selected while you browse or edit different item records. It no longer resets when another item is selected. Physical TM compatibility shows Pokemon marked present in game by default. **Show all Pokemon** reveals every loaded Personal row without changing compatibility data.

## Editing TM Compatibility

For a physical TM, change individual Pokemon entries or use **Enable All**, **Disable All**, and **Restore Vanilla**. Group actions include entries hidden by search and follow **Show all Pokemon**. Compatibility stays in the item draft until saved; canceling or failing validation does not leave partial edits.

When enabling moves, KM Editor reserves a distinct free position for each new compatibility entry and grows the compatibility list when necessary. For example, enabling two new moves when a Pokemon has one empty position keeps both additions instead of overwriting the first. Existing entries and unrelated Pokemon fields are preserved in every supported output mode.

## Unassigned TM162 Through TM201

Supported sources project 40 KM-owned slots, TM162 through TM201, as **Unassigned**. They map to item IDs 2222 through 2261 and are not physical item rows until assigned. Blank slots do not appear in Pokemon compatibility or Shops and do not create output.

Assign one nonzero move in Items, stage and apply the item change, then reload the project. The first apply materializes only that exact item row and its canonical elemental disc icon. Compatibility and Shops become available only after reload. Bug Buzz and move 405 have no privileged slot.

An existing exact owned extension is ordinary source data. Setting its TM move back to **Unassigned** removes only that owned row after all Shop references are removed. It does not rewrite Pokemon compatibility. Ordinary TM1 through TM160 rows cannot be removed through this workflow. Foreign rows are preserved instead of being relabeled or overwritten.

While a slot remains projected, only its TM move can be assigned. Its item type, pocket, TM number, machine index, and internal identity stay fixed. After apply and reload, supported ordinary item fields such as price can follow the normal Items workflow. Legacy TM recovery remains authoritative and must be applied first when the project reports that requirement.

## Revert A Selected Item To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage the complete verified base record for the selected item, including values that are visible but not individually editable.

For a physical TM, restoration also returns Pokemon compatibility to the exact verified base positions and restores the canonical elemental disc icon after checking Pokemon species and form identity. Unrelated compatibility positions and unrelated pending edits remain unchanged.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected item first. An item that cannot be matched safely to one exact verified base row is blocked with a diagnostic.

If unrelated items suddenly target Pokemon, or a converted item says it will have no effect, stop and follow the item recovery steps in troubleshooting before producing more output.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Dump Importer|Legends-Z-A-Dump-Importer]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
