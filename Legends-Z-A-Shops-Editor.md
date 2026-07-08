# Shops Editor

This Legends Z-A page covers shop inventories, display order, currencies, and unlock conditions.

It uses the Z-A shop lineup and item data that KM Editor can map. It is separate from [[Shops Editor]] and [[Shops Editor|Scarlet-and-Violet-Shops-Editor]].

## What It Shows

* Shop list with inventory counts.
* Selected shop provenance.
* Inventory rows with item names, display order, currency, price context, and unlock condition data.
* Condition kind, comparison, and argument fields with readable condition labels where mapped.
* Technical machine item choices from the Z-A item table, including high numbered TMs that are present in the game data.

## What You Can Edit

* Item in an inventory slot.
* Display order.
* First condition kind.
* Condition comparison.
* Condition arguments.
* Add item rows where the editor has a selected item.
* Remove item rows through the staged shop edit flow.

## Conditions

Known condition kinds are displayed by name. Condition arguments remain numeric because the game can use raw flag, phase, work value, or item arguments depending on the condition kind.

## Save Behavior

Saving a shop stages inventory and condition changes into the active session. Add and remove item row actions use the same staged shop edit flow, so the row count change can be reviewed before output is written.

## When To Use This

* Editing shop lineups.
* Reordering inventory display.
* Adjusting simple unlock conditions.
* Reviewing shop source files and item price context.
* Adding technical machines to shop lineups while keeping the real Z-A item ID.

## Notes

Condition editing focuses on the first condition group exposed by the editor. More complex condition rewrites are future work.

Shop item selectors use known Z-A item records. That keeps TM entries tied to the same item IDs the Items editor writes, including TM101 and the higher numbered TM range.
