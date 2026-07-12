# Scarlet And Violet Items Editor

The Items Editor changes Scarlet and Violet item records from:

`world/data/item/itemdata/itemdata_array.bin`

Item names come from the project's text data, while item behavior is stored in the item record itself.

## Editable Item Data

The current editable fields cover:

* Buy price and BP price.
* Field pocket, sort order, item type, item group, and group ID.
* Throw power, field function, and whether the item can be used on a Pokemon.
* Healing, PP, friendship, and EV effect values.
* Machine move assignment for real Scarlet and Violet machine item records.
* Evolution Item status.

The list and detail panel also show source values such as the derived sell price, icon, and battle function for context. A displayed value is not automatically editable. Raw IDs remain visible beside resolved names so custom or unnamed records can still be identified.

## Evolution Item Is A Separate Rule

**Can use on Pokemon** and **Evolution Item** are not interchangeable. Turning on **Can use on Pokemon** by itself does not create an evolution item.

When an eligible item is changed to **Evolution Item: Yes**, KM Editor sets the item record's evolution-use fields and assigns the item through the same conversion path used by working evolution stones. The Pokemon Editor then resolves Use Item evolutions by that assigned item ID and name.

An item that already has another field-use function, such as medicine or a form-change action, is rejected instead of having that behavior overwritten. Use an inert or held item when creating a custom evolution item.

Conversion capacity is limited by the safe reusable entries in the game's existing table. KM Editor uses only the supported allocation pool and reports an error instead of replacing protected entries or silently producing a partial conversion.

Changing the flag back to **No** removes the item's evolution eligibility and restores an evolution-only field function to None. Its conversion assignment can remain reserved so an existing encoded evolution is not silently reinterpreted. This is not a general reset of the item's other fields, and KM Editor preserves base conversions and unrelated custom data.

## Machine Move Safety

The machine move selector is enabled only for records that are actual Scarlet and Violet machine items. Names or numeric proximity are not used as proof that an ordinary item is a machine.

## Review Before Apply

Saving stages the item edit in [[Changes and Apply]]. An evolution item change can also stage its conversion table update, so the plan may contain more than one target file. The change summary should show the assigned item name rather than `n/a` when the mapping is known.

If an item can be selected in a Use Item evolution but behaves like an ordinary unusable item in game, verify that both the item record and conversion table are present in the same output. See [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] for safe isolation steps.
