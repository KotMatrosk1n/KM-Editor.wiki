# Items Editor

The Sword and Shield Items editor changes item records: prices, bag metadata, use flags and effects, medicine behavior, battle boosts, and TM or TR links.

## Before You Start

Validate a writable Sword or Shield project. Use [[Shops Editor]] when you only want to change which items a store carries. Item prices are part of the item record and are edited here.

## How To Use It

1. Open **Editors > Items** and search by ID or name.
2. Select an item and review its source layer and grouped fields.
3. Change the required fields and stage the item.
4. Review the staged values in [[Changes and Apply]].

## Example

To make an existing medicine cheaper, change its price and leave its effect fields alone. To change what the medicine does, review its applicable use flags and effect values together. Adding the same item to a store is a separate edit in [[Shops Editor]].

## Important Fields

Depending on the item, KM Editor can expose:

- Buy, sell, Watts, and alternate prices.
- Bag pocket, sort order, category, and stack metadata.
- Healing, PP, EV, friendship, boost, revive, and status-cure effects.
- Whether the item can be held, used in battle, or used on a Pokemon.
- TM and TR move references.

Controls and valid ranges come from the loaded item schema. Fields that do not apply to a record stay disabled or read only.

Buy and Sell are two views of one stored value. Sell uses integer division: `Sell = floor(Buy / 2)`. An odd Buy value is valid, so Buy `451` displays Sell `225`. Editing Sell to a changed value stores twice that value and therefore cannot preserve odd parity; leaving the displayed Sell unchanged preserves the current stored Buy value.

## TM And TR Compatibility

Select a TM or TR to review compatible Pokemon and change individual entries. **Enable All**, **Disable All**, and **Restore Vanilla** act on the eligible group, including entries hidden by search. **Show all Pokemon** controls whether Pokemon outside the default in-game list are included.

Compatibility changes stay in the item draft until it is saved. Canceling the draft or failing validation does not leave partial compatibility edits behind. Each TM or TR uses its own compatibility bit, so two machines that teach the same move can still have different compatible Pokemon.

Changing the move a machine teaches updates its disc sprite to match the move type. Editing a move's type in [[Moves Editor]] also refreshes the sprites of the TM and TR discs that teach it. The staged change writes the sprite ID to the item table.

## Technical Model

An item row contains several domains that the interface groups for readability, but staging still targets one item ID:

```mermaid
flowchart LR
    A["Selected item ID"] --> B["Price and bag metadata"]
    A --> C["Use flags and effects"]
    A --> D["Battle and medicine values"]
    A --> E["TM or TR link"]
    B --> F["One atomic item update"]
    C --> F
    D --> F
    E --> F
```

Storage-range validation answers whether a value can be encoded. It does not prove that every novel combination has meaningful runtime code behind it.

## Data Ownership

The item table is `romfs/bin/pml/item/item.dat`. It combines an item-ID index with raw item rows, which means the displayed item ID identifies the logical record even when multiple IDs or custom output involve row indirection. The editor resolves that mapping before it stages the selected record.

Message tables supply item and move labels but are not rewritten by an item-data change. TM and TR controls store move references inside the item record; the move's own power, type, and effects remain in [[Moves Editor]].

## Output And Safety

Ordinary item fields stage an atomic update to the selected item record and preserve unrelated item rows. TM or TR compatibility also stages the affected Pokemon Data records; it does not change the move's own stats.

Shop inventory and item behavior are separate. Changing an item here does not automatically add it to a shop.

## Common Problems Or Limits

- **An item is not in a dropdown:** it may not be a valid option for that field.
- **The game says the item has no effect:** the relevant use flags and effects must agree; enabling one flag alone cannot invent runtime behavior.
- **A price looks unchanged in a shop:** confirm the edited item record was applied and that the active Output Root is loading.

Related: [[Shops Editor]], [[Pokemon Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
