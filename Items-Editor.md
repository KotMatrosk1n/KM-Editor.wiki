# Items Editor

The Sword and Shield Items editor changes item records: prices, bag metadata, use flags and effects, medicine behavior, battle boosts, and TM or TR links.

## Before You Start

Validate a writable Sword or Shield project. Use [[Shops Editor]] when you only want to change which items a store carries. Item prices are part of the item record and are edited here.

## How To Use It

1. Open **Editors > Items** and search by ID or name.
2. Select an item and review its source layer and grouped fields.
3. Change the required fields and stage the item.
4. Review the staged values in [[Changes and Apply]].

## Important Fields

Depending on the item, KM Editor can expose:

- Buy, sell, Watts, and alternate prices.
- Bag pocket, sort order, category, and stack metadata.
- Healing, PP, EV, friendship, boost, revive, and status-cure effects.
- Whether the item can be held, used in battle, or used on a Pokemon.
- TM and TR move references.

Controls and valid ranges come from the loaded item schema. Fields that do not apply to a record stay disabled or read only.

Buy and Sell are two views of one stored value. Editing either keeps the 2 to 1 Buy-to-Sell relationship synchronized.

## Output And Safety

Staging creates one atomic item update. KM Editor writes the item ID represented by the selected record and preserves unrelated item rows.

Shop inventory and item behavior are separate. Changing an item here does not automatically add it to a shop.

## Common Problems Or Limits

- **An item is not in a dropdown:** it may not be a valid option for that field.
- **The game says the item has no effect:** the relevant use flags and effects must agree; enabling one flag alone cannot invent runtime behavior.
- **A price looks unchanged in a shop:** confirm the edited item record was applied and that the active Output Root is loading.

Related: [[Shops Editor]], [[Pokemon Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
