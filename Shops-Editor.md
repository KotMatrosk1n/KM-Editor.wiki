# Shops Editor

The Sword and Shield Shops editor changes which items a store carries and the order of that inventory.

## Before You Start

Validate a writable project. Decide whether you are changing the store lineup or the item itself: inventory belongs here, while item prices, effects, and base metadata belong in [[Items Editor]].

## How To Use It

1. Open **Economy > Shops** and select a store.
2. Change an Item ID, add or remove an item, or set the inventory to the desired ordered list.
3. Stage the shop and review the edits in [[Changes and Apply]].

Use **Open in Items** when the selected product's behavior needs to change.

## Example

Adding an existing medicine to a shop makes that item ID appear in the ordered inventory. Its price and healing behavior still come from the item record. Moving it upward changes display order; it does not create a per-shop price.

## Important Behavior

The shop workflow owns the inventory list. It does not expose independent per-shop price or stock fields. Use [[Items Editor]] when the product's price or behavior needs to change.

```mermaid
flowchart LR
    A["Shop inventory"] --> B["Ordered item IDs"]
    B --> C["Selected item record"]
    C --> D["Price and behavior from Items Editor"]
```

This separation is why a shop edit and an item edit can be staged independently even when they affect the same product in game.

## Data Ownership

The current shop source is `romfs/bin/appli/shop/bin/shop_data.bin`; older projects can be read from `romfs/bin/app/shop/shop_data.bin`. A shop record stores an ordered sequence of item IDs. The editor writes that sequence and verifies the requested rows after serialization.

Prices are resolved by following each ID into `romfs/bin/pml/item/item.dat`. There is no per-shop price field to preserve or override in this workflow.

## Output And Safety

KM Editor stages the requested inventory changes deliberately. Unchanged shops remain untouched.

## Common Problems Or Limits

- **The item behaves the same:** shop rows do not change item effects.
- **The price did not change:** edit the item record in [[Items Editor]].
- **A row disappeared:** it was removed from the saved inventory list.

Related: [[Items Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
