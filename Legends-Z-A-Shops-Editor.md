# Legends Z-A Shops Editor

Shops Editor changes mapped Z-A inventory rows and the first unlock condition group stored on each row. Use it to replace an item, reorder a lineup, or adjust a supported availability gate without rewriting unrelated shop data.

## Typical Workflow

1. Open **Shops** and select a shop or standalone lineup.
2. Choose **Start Editing**.
3. Edit an existing inventory row, add a row, or remove a row.
4. Save the local draft, then review the resulting Shops changes in **Changes**.
5. Apply only after the final item order and condition summary match your intent.

## What You Can Edit

* the item in an inventory row;
* display order;
* first condition kind and comparison;
* numeric condition arguments;
* add or remove an inventory row.

Item selectors use real records from the active Z-A Items workflow, including machine items. Known condition kinds receive readable names, but their arguments stay numeric because their meaning can be a flag, phase, work value, item, or another game-specific value.

Add, remove, and field changes are staged in the normal Changes session so row count changes can be reviewed before output. More complex condition groups and free form condition rewrites are not currently exposed.

Display order must remain one exact 1 through N permutation after add, remove, reorder, preview, and apply. Each row keeps its condition data when moved. A duplicated, skipped, or ambiguous order is blocked instead of being normalized silently.

Eligible projects can select `TM162 Bug Buzz`. If the final lineup references that projected item and no physical owned row exists yet, the reviewed plan includes both lineup and item data and applies them atomically. A foreign item 2222 remains an ordinary item and cannot trigger KM provisioning.

## Inventory And Condition Ownership

```mermaid
flowchart LR
    A["Shop record"] --> B["Referenced lineup"]
    B --> C["Inventory row"]
    C --> D["Item ID and display order"]
    C --> E["First condition kind"]
    E --> F["Comparison and numeric arguments"]
    D --> G["Reviewed Shops change"]
    F --> G
    H["Items workflow"] -.->|Names and valid item IDs| D
```

The shop record identifies the lineup and broader shop context. The editable row owns the item, display index, and its first condition. Item names and machine labels come from Items, but changing a shop row does not change the item record itself.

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
