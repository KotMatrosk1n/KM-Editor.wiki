# Shops Editor

The Shops editor is for shop inventories, row order, item prices, stock values, and source provenance. It is where you make marts useful, dangerous, generous, cruel, or all four if your economy design is feeling spicy.

## What It Shows

- Shop list grouped by shop source and type.
- Selected shop inventory rows.
- Item, money, stock, and source context for each row.
- An Open in Items action for jumping from a shop row to the corresponding item record.

## What You Can Edit

- Inventory item.
- Money price.
- Stock value where applicable.
- Row order through move controls.
- Row removal.

```mermaid
flowchart TB
    A["Shop"] --> B["Inventory rows"]
    B --> C["Item"]
    B --> D["Shop price"]
    B --> E["Stock"]
    C --> F["Open in Items"]
    F --> G["Item behavior, pouch, effects, base prices"]
```

Use Open in Items when the shop row is right but the item itself needs work. Shop data decides what appears in the store. Item data decides what that thing actually is.

## When To Use This

- Rebuilding marts and specialty shops.
- Adjusting shop prices without editing item base price.
- Removing blank inventory rows.
- Checking item behavior in [[Items Editor]].

## Notes

Rows with item None are removed on Save Changes so blank inventory slots are not written into shops. Blank shop rows are not content. They are future bug reports wearing a tiny hat.
