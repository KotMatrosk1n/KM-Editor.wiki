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
* machine move assignment and TM number for base and added physical TMs;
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

Base and added physical TMs support numbers 1 through 201. Each physical TM must have a unique number, with sort number N and machine index N minus one. Added rows retain their stable item IDs when renumbered. Choosing an occupied number swaps its owner with the selected TM; an available number needs no reciprocal edit.

Changing the taught move migrates Pokemon compatibility from the original assignment while retaining existing compatibility for the selected move without duplicate references. Complete batches use the original assignments, so swaps do not cascade through each other. Moves with no prior compatibility are allowed. The disc icon follows the taught move type. Final duplicate physical TM move assignments and incompatible sources remain invalid. Renumbering alone does not write compatibility data.

### TM Ownership Model

```mermaid
flowchart TD
    A["Physical TM item"] --> B["Taught move ID"]
    A --> C["Displayed TM number and sort number"]
    B --> D["Pokemon compatibility references"]
    B --> E["Disc icon from runtime move type"]
    C --> F["Reciprocal number swap when occupied"]
    D --> G["One reviewed combined output"]
    E --> G
    B --> G
```

These are two different edits:

* Choosing another **TM number** exchanges numbering ownership with the item that currently owns that number. It leaves both taught moves and both item identities unchanged.
* Choosing another **taught move** keeps the selected item identity, migrates compatibility and merges existing selected move references, and updates the disc icon. It does not renumber the TM.

For example, assigning number 25 to the item currently numbered 12 makes the former number-25 owner take 12. Assigning a different taught move to that same item is a separate staged operation with separate compatibility checks.

**Show Unused Items** defaults unchecked and remembers the selected state across browsing, output refresh, project changes and app restart. Physical TM compatibility shows Pokemon marked present in game by default. **Show all Pokemon** reveals every loaded Personal row without changing compatibility data.

## Editing TM Compatibility

For a physical TM, change individual Pokemon entries or use **Enable All**, **Disable All**, and **Restore Vanilla**. Group actions include entries hidden by search and follow **Show all Pokemon**. Compatibility stays in the item draft until saved; canceling or failing validation does not leave partial edits.

When enabling moves, KM Editor reserves a distinct free position for each new compatibility entry and grows the compatibility list when necessary. For example, enabling two new moves when a Pokemon has one empty position keeps both additions instead of overwriting the first. Existing entries and unrelated Pokemon fields are preserved in every supported output mode.

## Unassigned TM162 Through TM201

Supported sources project 40 KM-owned slots, TM162 through TM201, as **Unassigned**. They map to item IDs 2222 through 2261 and are not physical item rows until assigned. Blank slots do not appear in Pokemon compatibility or Shops and do not create output.

Assign a nonzero move in Items. You can stage its TM number and supported ordinary item fields in the same batch, then Review and Apply once. The first Apply materializes only that exact item row and required companion output. Compatibility and Shops become available after Apply and reload. No move has a privileged slot.

For example, assign Vine Whip to unused TM201, choose TM161 and stage both changes before applying. The stable item ID remains 2261. If another physical TM owns 161, numbering swaps with that item. If a selected move is freed by another assignment in the same batch, the final assignment map determines whether the result is valid.

An existing exact owned extension is ordinary source data. Setting its TM move back to **Unassigned** removes only that owned row after all Shop references are removed. It does not rewrite Pokemon compatibility. Ordinary TM1 through TM160 rows cannot be removed through this workflow. Foreign rows are preserved instead of being relabeled or overwritten.

A projected slot needs a valid pending move assignment before its other supported item changes can apply. Assignment, numbering and ordinary item values can share that operation; the internal item identity remains fixed. Compatibility for the newly assigned move still requires Apply and reload first. Legacy TM recovery must be applied first when the project reports that requirement.

## Combined Output

TM changes can share a session with supported Pokemon, item price and other editor changes. Standalone output includes the archive descriptor entries for every affected table, including Personal when compatibility changes. Trinity Mod Manager and Trinity Bypass use their own layouts. Successive Items and Pokemon operations preserve shared ownership and unrelated fields.

A TM number change alone affects item numbering. A move change can additionally require Personal and its elemental disc icon. The reviewed target list shows the physical write scope rather than assuming every TM edit needs every companion file.

## Revert A Selected Item To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage the complete verified base record for the selected item, including values that are visible but not individually editable.

For a physical TM, restoration uses Pokemon species and form identity plus vanilla move membership. It remains valid when compatibility positions have moved and can grow the list when necessary. It restores the canonical elemental disc icon while preserving unrelated compatibility and pending edits. If compatibility is unchanged, no Personal file is written.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected item first. An item that cannot be matched safely to one exact verified base row is blocked with a diagnostic.

If unrelated items suddenly target Pokemon, or a converted item says it will have no effect, stop and follow the item recovery steps in troubleshooting before producing more output.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Dump Importer|Legends-Z-A-Dump-Importer]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
