# Shops Editor

This Scarlet and Violet page covers shop inventories, TM Machine recipes, unlock conditions, badge-gated rows, and source provenance.

It is separate from [[Shops Editor]] because Scarlet and Violet shop data has its own row shapes, unlock fields, and source files.

## What It Shows

* Shop list with shop type, name, inventory, location, item count, and item summary.
* Selected shop inventory rows in a scrollable editor table.
* Selected slot details under the inventory table.
* Item, sort order, unlock condition, condition value, and badge count fields for normal shop rows.
* TM Machine recipe fields where the selected row comes from TM Machine data.
* Source file and layer provenance for the selected shop.

```mermaid
flowchart LR
    A["Shop"] --> B["Inventory rows"]
    B --> C["Item"]
    B --> D["Unlock condition"]
    B --> E["Badge gate"]
    B --> F["TM Machine recipe"]
```

## What You Can Edit

* Inventory item.
* Sort order.
* Unlock condition.
* Condition value.
* Badge count for badge-gated rows.
* TM Machine move, LP cost, materials, and regional fields where the selected row supports them.

When the unlock condition is badge based, KM Editor presents the condition value and badge count as valid dropdown choices and keeps the paired values synchronized.

## Condition Labels

Known unlock conditions are shown with readable labels. Raw condition values remain visible when KM Editor cannot safely turn the value into a constrained dropdown. That is the editor choosing honesty over a fake friendly label, which is rude but useful.

## Save Behavior

Saving shop edits stages inventory row changes into the active session. Apply still goes through [[Changes and Apply]], so shop edits can be reviewed and removed before output is written.

Shop loading uses the Scarlet and Violet data cache when cache support is enabled for the project. That helps repeated shop work avoid reopening and decoding the same source archive data from scratch.

## When To Use This

* Editing marts and specialty shop inventory rows.
* Editing TM Machine recipe data in the same shop workflow.
* Reviewing unlock conditions without guessing which raw row a shop came from.
* Keeping Scarlet and Violet shop edits decoupled from the Sword and Shield shop editor.

## Notes

The editor focuses on existing shop rows. Adding entirely new shop inventories or new row counts is still future work.

Condition values can be raw data when the selected condition is not one KM Editor can safely model as a constrained option.
