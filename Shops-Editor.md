# Shops Editor

The Sword and Shield Shops editor changes which items a store carries and the order of that inventory.

## Before You Start

Validate a writable project. Decide whether you are changing the store lineup or the item itself: inventory belongs here, while item prices, effects, and base metadata belong in [[Items Editor]].

## How To Use It

1. Open **Economy > Shops** and select a store.
2. Change an Item ID, add or remove an item, or set the inventory to the desired ordered list.
3. Save the shop and review the staged edits in [[Changes and Apply]].

Use **Open in Items** when the selected product's behavior needs to change.

## Important Behavior

The shop workflow owns the inventory list. It does not expose independent per-shop price or stock fields. Use [[Items Editor]] when the product's price or behavior needs to change.

## Output And Safety

KM Editor stages the requested inventory changes deliberately. Unchanged shops remain untouched.

## Common Problems Or Limits

- **The item behaves the same:** shop rows do not change item effects.
- **The price did not change:** edit the item record in [[Items Editor]].
- **A row disappeared:** it was removed from the saved inventory list.

Related: [[Items Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
