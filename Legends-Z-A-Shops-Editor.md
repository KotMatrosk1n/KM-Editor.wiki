# Legends Z-A Shops Editor

Shops Editor changes mapped Z-A inventory rows, the first unlock condition group stored on each row, and the referenced item's global price and stack cap. Use it to replace an item, reorder a lineup, adjust a supported availability gate, or change the global item values shown by the selected shop currency.

## Typical Workflow

1. Open **Shops** and select a shop or standalone lineup.
2. Choose **Start Editing**.
3. Edit an existing inventory row, add or remove a row, or change its global Price or Stock value.
4. Save the local draft, then review the resulting Shops and Items changes in **Changes**.
5. Apply only after the final item order, conditions, Price, and Stock match your intent.

## What You Can Edit

* the item in an inventory row;
* display order;
* first condition kind and comparison;
* numeric condition arguments;
* add or remove an inventory row;
* the global item price selected by the shop currency;
* the item's global stack cap shown as Stock.

Item selectors use real records from the active Z-A Items workflow, including machine items. Known condition kinds receive readable names, but their arguments stay numeric because their meaning can be a flag, phase, work value, item, or another game-specific value.

Price edits target the global item field selected by the Shop currency. Money Shops edit `price`, Shop kind 7 edits `megaShardPrice`, and Shop kind 8 edits `colorfulScrewPrice`. Stock edits the item's global `stackCap`, not a per-Shop quantity. Prices accept 0 through 9,999,999. Edited stack caps accept 1 through 9,999; a loaded value of 0 remains visible for diagnosis and repair.

Because these are global item fields, changing Price or Stock updates every Shop occurrence of that item. Current staged Items values remain authoritative when a lineup changes or Shops refreshes.

Add, remove, and field changes are staged in the normal Changes session so row count changes can be reviewed before output. More complex condition groups and free form condition rewrites are not currently exposed.

Display order must remain one exact 1 through N permutation after add, remove, reorder, preview, and apply. Each row keeps its condition data when moved. A duplicated, skipped, or ambiguous order is blocked instead of being normalized silently.

Only physical loaded item rows appear in Shop item selectors. A blank TM162 through TM201 slot must be assigned in Items, applied, and reloaded before a Shop can reference it. Shops never materializes an unused TM slot.

## Inventory And Condition Ownership

```mermaid
flowchart LR
    A["Shop record"] --> B["Referenced lineup"]
    B --> C["Inventory row"]
    C --> D["Item ID and display order"]
    C --> E["First condition kind"]
    E --> F["Comparison and numeric arguments"]
    D --> G["Reviewed Changes session"]
    F --> G
    H["Items workflow"] -.->|Names and valid item IDs| D
    H --> I["Global price and stack cap"]
    I --> G
```

The shop record identifies the lineup and broader shop context. The editable lineup row owns the item, display index, and its first condition. Item names and machine labels come from Items. Changing lineup identity, order, or conditions does not change the item record, while Price and Stock deliberately stage the global fields owned by that referenced item.

## Condition Encoding

| Stored value | Condition kind | Argument meaning |
| ---: | --- | --- |
| `0` | Force condition | Existing force-condition arguments |
| `1` | Scenario phase | Phase value |
| `2` | Flag condition | Flag ID |
| `3` | Work value condition | Work ID and compared value |
| `4` | Have item condition | Item ID and optional count |

Comparisons use closed choices: `0` always or present, `1` equal, `2` not equal, `3` less than, `4` less than or equal, `5` greater than or equal, and `6` greater than. The editor keeps arguments numeric because the same stored positions have different meanings under different condition kinds.

For example, changing a row from a flag condition to a have-item condition also changes how its arguments are interpreted. Review the final kind, comparison, and argument summary as one unit; do not treat the numbers as portable between kinds.

## Safety And Limits

Only the first mapped condition group is writable. Additional groups remain preserved and unexposed. Unknown item references remain visible with diagnostics, while new item choices must resolve to real loaded Items records.

See also: [[Items Editor|Legends-Z-A-Items-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
