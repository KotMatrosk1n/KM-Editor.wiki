# Items Editor

The Items editor handles item records: prices, bag metadata, use effects, medicine flags, battle boosts, TM/TR links, and source provenance. It is also a very good place to discover that item data has more hidden levers than anyone asked for.

## What It Shows

- Item list with ID, name, category, buy price, sell price, watts price, alternate price, and source layer.
- Selected item details and source file.
- Grouped edit fields for prices, bag metadata, use effects, use flags, and item data.

## What You Can Edit

- Money prices, sell prices, watts prices, and alternate prices.
- Bag pouch, sort, category, and other metadata where mapped.
- Medicine effects such as HP, PP, EV, friendship, boosts, status cures, revive behavior, and related flags.
- TM/TR move relationships where options are available.

```mermaid
flowchart LR
    A["Shop row price"] --> B["Shops Editor"]
    C["Item behavior and base prices"] --> D["Items Editor"]
    B --> E["What this shop sells"]
    D --> F["What the item is and does"]
    E --> G["In game shop result"]
    F --> G
```

Shop rows and item records are related, but they are not the same knob. Shops control inventory rows and shop prices. Items control the item's own data and behavior.

## When To Use This

- Shop economy work.
- Medicine and battle item tuning.
- TM/TR mapping checks.
- Item metadata cleanup.

## Notes

The Items editor pairs naturally with [[Shops Editor]], which can open a selected shop inventory item in Items for deeper item edits. Edit the shop price in Shops, edit the item's actual behavior here.
