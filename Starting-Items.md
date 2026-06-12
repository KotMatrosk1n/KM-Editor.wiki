# Starting Items

Starting Items is an Advanced Editor for adding item grants at startup through [[Bag Hook]]. It does not install its own AMX hook. It writes payload into Bag Hook slots 2-20.

Slot 1 is never used by Starting Items because it is reserved for [[Royal Candy]].

## Dependency

Starting Items requires Bag Hook V2 to be installed first.

If Bag Hook is missing, the editor loads with a blocked state and staging shows a dependency warning. Install Bag Hook from the Hooks section before trying to stage Starting Items.

If Bag Hook is present but marked as needing repair, Starting Items can still be staged. During apply, KM Editor repairs the shared Bag Hook AMX layout first by moving the Bag Hook marker out of executable code and into AMX data, then writes the selected slots 2-20.

## Slot Range

Starting Items can use:

- Slot 2
- Slot 3
- ...
- Slot 20

That gives 19 possible startup grants.

Slot 1 is reserved for Royal Candy and cannot be selected or written by Starting Items.

```mermaid
flowchart LR
    A["Slot 1"] --> B["Royal Candy only"]
    C["Slots 2 to 20"] --> D["Starting Items"]
    D --> E["Item id"]
    D --> F["Quantity"]
    E --> G["Bag Hook AddItem call"]
    F --> G
```

| Slot | Owner | Editable here |
| --- | --- | --- |
| 1 | Royal Candy | No |
| 2-20 | Starting Items | Yes |

## What It Writes

Starting Items writes to:

`romfs/bin/script/amx/main_event_0020.amx`

It uses Bag Hook's existing V2 slot bank. Each occupied slot stores:

- Item id.
- Quantity.
- AddItem call shape.

Unselected slots stay empty. Staging Starting Items does not fill all slots automatically. Empty slots remain disabled no op cells.

## Key Item Quantities

Key items default to quantity 1 and are locked to quantity 1. This prevents invalid or misleading quantities for item types that should not stack like normal consumables.

Normal items can use quantities in the supported Bag Hook range.

## Apply Flow

The normal flow is:

1. Install [[Bag Hook]].
2. Open Starting Items.
3. Select items and quantities for slots 2-20.
4. Stage the grants.
5. Review the change plan.
6. Apply to the LayeredFS output root.

The base AMX file is not edited directly.

## Save File Warning

Clearing Starting Items is designed to touch only Bag Hook slots owned by Starting Items. In theory that cleanup is safe, but it is highly recommended that players do not clear or uninstall Starting Items on a current save file that has already received those startup grants. Clearing the slots does not rewind inventory or save progress, so treat Starting Items as install and keep for active playthroughs and keep a save backup before removing them.

## Clearing Starting Items

Starting Items are removed by clearing selected Starting Items slots and applying the slot update. This only changes slots 2-20. It does not remove Bag Hook and does not change Royal Candy slot 1.

If Bag Hook itself is uninstalled, Starting Items are removed as a dependent output because their slot bank no longer exists.

## Interaction With Royal Candy

Royal Candy always uses slot 1. Starting Items always use slots 2-20. This means:

- Installing Royal Candy after Starting Items preserves Starting Items.
- Updating Starting Items after Royal Candy preserves Royal Candy.
- Removing Royal Candy clears only slot 1 and preserves Starting Items.
- Clearing Starting Items does not touch slot 1.

## Troubleshooting

If staging is blocked:

- Install Bag Hook first.
- Confirm the Bag event AMX file can be read.
- Resolve any Bag Hook conflict state before trying to edit slots.

If a slot shows a conflict, the slot cells do not match Bag Hook V2's empty or AddItem grant shape. KM Editor will not overwrite a conflict silently; reinstall or clean up the hook state first.
