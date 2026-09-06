# Scarlet And Violet Items Editor

The Items Editor changes Scarlet and Violet item records from:

`world/data/item/itemdata/itemdata_array.bin`

Item names come from the project's text data, while item behavior is stored in the item record itself.

For an ordinary edit, select an item, change only the fields you need, stage the item, and review its target files in [[Changes and Apply]]. Creating an evolution item needs one extra relationship, so read [How Evolution Items Work](#how-evolution-items-work) before applying one.

## Editable Item Data

The current editable fields cover:

- Buy price and BP price.
- Field pocket, sort order, item type, item group, and group ID.
- Throw power, field function, and whether the item can be used on a Pokemon.
- Healing, PP, friendship, and EV effect values.
- Machine move assignment for real Scarlet and Violet machine item records.
- Evolution Item status.

The list and detail panel also show source values such as the derived sell price, icon, and battle function for context. A displayed value is not automatically editable. Raw IDs remain visible beside resolved names so custom or unnamed records can still be identified.

For example, changing **Buy price** affects the mapped price field. It does not rewrite the item name, icon, description, or an unrelated battle function merely because those values appear in the same detail panel.

Sell price is a derived view of the stored Buy price: `Sell = floor(Buy / 2)`. Buy `451` therefore displays Sell `225`; an odd stored Buy value is valid. A changed Sell-only import stores twice the entered Sell because that view cannot encode odd parity, while an unchanged displayed Sell value is skipped and preserves the stored Buy value.

Battle boost fields are not exposed as mapped controls. Their presence in the source does not make a nearby item field a safe substitute.

## How Evolution Items Work

**Can use on Pokemon** and **Evolution Item** are not interchangeable. Turning on **Can use on Pokemon** by itself does not create an evolution item.

Scarlet and Violet Use Item evolution rows do not store the public item ID directly. They store a parameter that resolves through:

`world/data/battle/plib_item_conversion/plib_item_conversion_array.bin`

When an eligible item is changed to **Evolution Item: Yes**, KM Editor sets the item record's evolution-use fields and assigns the item through that conversion table. The Pokemon Editor then shows the assigned item ID and name instead of exposing the internal parameter as if it were an item.

```mermaid
flowchart LR
    A["Eligible item record"] -->|Evolution Item: Yes| B["Evolution-use fields"]
    A --> C["Safe conversion-table assignment"]
    C --> D["Internal evolution parameter"]
    D --> E["Use Item evolution row"]
    E --> F["Displayed item ID and name"]
```

An item that already has another field-use function, such as medicine or a form-change action, is rejected instead of having that behavior overwritten. Use an inert or held item when creating a custom evolution item.

Conversion capacity is limited by the safe reusable entries in the game's existing table. KM Editor uses only the supported allocation pool and reports an error instead of replacing protected entries or silently producing a partial conversion.

Changing the flag back to **No** removes the item's evolution eligibility and restores an evolution-only field function to None. Its conversion assignment can remain reserved so an existing encoded evolution is not silently reinterpreted. This is not a general reset of the item's other fields, and KM Editor preserves base conversions and unrelated custom data.

### Example: Create A Custom Use Item Evolution

1. In Items, choose an inert or held item that has no conflicting field-use function.
2. Set **Evolution Item** to **Yes** and stage it.
3. In Pokemon, add or edit a Use Item evolution and select that item by its resolved name.
4. Review the complete plan. The item table and conversion table can both appear, together with the Pokemon data required by the evolution.

If allocation is unavailable, stop at the reported error. Selecting a nearby numeric parameter is not a safe substitute because the parameter is not the item ID.

## Machine Move Safety

The machine move selector is enabled only for records that are actual Scarlet and Violet machine items. Names or numeric proximity are not used as proof that an ordinary item is a machine.

The machine catalog requires the machine pocket, machine field function, machine item type, a positive move assignment, and a localized `TM###` item name. **Group ID** is not treated as a machine number, so an otherwise valid ungrouped machine can remain editable while an ordinary item with a nearby ID stays excluded.

## TM Compatibility

Select a TM to review compatible Pokemon and change individual entries. **Enable All**, **Disable All**, and **Restore Vanilla** act on the eligible group, including entries hidden by search. **Show all Pokemon** controls whether Pokemon outside the default in-game list are included.

These changes remain in the item draft until saved. Canceling the draft or failing validation leaves no partial compatibility edits. Compatibility is stored in Pokemon Data, separately from the item record's taught move assignment, so both owners can appear in the output plan.

## Stage And Output

Staging adds the item edit in [[Changes and Apply]]. An evolution item change can also stage its conversion table update, so the plan may contain more than one target file.

If an item can be selected in a Use Item evolution but behaves like an ordinary unusable item in game, verify that both the item record and conversion table are present in the same output. See [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] for safe isolation steps.
