# Items Editor

This Scarlet and Violet page covers item records, prices, bag metadata, field use behavior, medicine values, friendship values, and TM move assignments.

It is separate from [[Items Editor]] because Scarlet and Violet item records are FlatBuffer data and do not share every Sword and Shield field shape.

## What It Shows

* Item list with ID, English name, category, prices, and source layer.
* Selected item details and source file.
* Grouped edit fields for prices, bag metadata, item data, use flags, use effects, and TM data.
* Readable item type, bag pocket, item group, battle function, and field function labels.
* TM group labels based on the actual Scarlet and Violet TM item catalog.

## What You Can Edit

* Buy price, sell price, BP price, and related price fields where present.
* Bag pocket, sort index, item type, item group, group ID, and field function where mapped.
* Can use on Pokemon as a field use helper.
* Evolution item flag, which controls whether the active item row appears in direct use evolution choices.
* HP, PP, EV, friendship, heal, and related use effect values.
* TM move assignment for records that are actual TM items.

```mermaid
flowchart LR
    A["Item row"] --> B["Item metadata"]
    A --> C["Field use"]
    A --> D["Use effects"]
    A --> E{"TM item?"}
    E -->|Yes| F["TM move"]
    E -->|No| G["TM move disabled"]
```

## Save Behavior

Saving an item stages only the edited mapped fields. Pokemon evolution selectors read the current item metadata, so custom items become available for direct use evolution methods only after their Evolution item flag is enabled. Can use on Pokemon remains separate from evolution eligibility. TM move assignment changes stay on the item record that owns the TM data, and non TM records keep their TM controls disabled.

## When To Use This

* Adjusting item prices.
* Editing medicine and field use behavior.
* Reviewing item groups and bag placement.
* Changing Scarlet and Violet TM move assignments on real TM records.

## Notes

The TM move field is enabled only for actual TM items. Non TM records keep the field disabled so an ordinary item cannot accidentally become a partial TM record from the UI alone.

Ungrouped TM records stay editable when their TM pocket, function, type, label, and move data identify them as real TM items.

Battle boost fields are not exposed yet. Scarlet and Violet store those values differently from the Sword and Shield item panel, so KM Editor keeps them out until they have their own mapped editor behavior.
