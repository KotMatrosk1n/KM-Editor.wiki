# Placement Editor

The Sword and Shield Placement editor inspects and edits overworld objects, including Pokemon spawners, visible and hidden items, NPCs, triggers, messages, travel objects, and technical placement records.

## Before You Start

Validate the exact Sword or Shield Output Root you intend to edit. Placement loads a large object graph on first open, so the initial load can take longer than later edits.

## How To Use It

1. Open **Editors > Placement**.
2. Search or use the category groups to find an object.
3. Confirm the map, object identity, source, and linked data.
4. Edit enabled fields and choose **Stage Changes**.
5. Review the exact pending values in [[Changes and Apply]].

## Example

For the Isle of Armor Wailord, you can stage stored Position X, Y, or Z changes. Scale and rotation remain controlled by its script, so exposing those values as writable would create output that the game immediately replaces. The inspector still shows context that helps identify the object.

## Important Behavior

- Stored Position X, Position Y, Position Z, and Rotation Y values are editable where the selected record carries them.
- Item ID, Quantity, and Chance are editable for supported item records and pools.
- A field omitted from the binary stays read only; KM Editor does not pretend nonexistent storage can be patched.
- Scale, other rotations, IDs, references, Pokemon data, bounds, and raw context may be shown for identification but are not general-purpose editable fields.
- Visible and hidden item records use their actual storage mode and item identity.
- `StaticObject` links show the matching zero-based Static Encounter record when it can be resolved.

Some values are owned by game scripts at runtime. For example, the Isle of Armor Wailord's position can be changed, while its script-controlled scale and rotation stay locked because the game reapplies them.

## Object And Runtime Layers

```mermaid
flowchart TD
    A["Placement record"] --> B["Stored transform or item-pool fields"]
    A --> C["IDs, links, bounds, and technical context"]
    B --> D["Field-level staged output"]
    E["Event script or AI"] --> F["Runtime override"]
    D --> G["Object loads in game"]
    G --> F
```

An editable stored value can therefore be technically written and still lose to later runtime logic. Read-only context helps you tell those ownership layers apart.

## Data Ownership

Placement output is stored in `romfs/bin/archive/field/resident/placement.gfpak`. The archive contains many flattened object families, so the editor carries the object key, archive member, source layer, and linked-row identity through staging.

Visible and hidden items can also resolve item hashes through `romfs/bin/pml/item/item_hash_to_index.dat`. Static links resolve into `romfs/bin/script_event_data/event_encount_data.bin`. Those files provide identity and cross-links; changing a Placement transform does not rewrite the item hash table or Static Encounter record.

## Output And Safety

Placement staging is atomic. If any requested field is invalid, none of that object's requested changes are staged. Linked flattened rows update together where they share the same stored transform or item pool.

After the first load, staged edits use compact responses and should remain responsive. Applying a related Static Encounter or Text edit refreshes retained Placement data when needed.

## Common Problems Or Limits

- **A field is read only:** it may be absent from storage, outside the supported field set, or owned by runtime logic.
- **The wrong output data appears:** validate paths after changing Output Root.
- **An object moved but the game restores it:** a script or AI may control that object after placement loads.
- **An item pool will not validate:** touched chance rows must form a valid total.

Related: [[Static Encounters Editor]], [[Behavior Editor]], [[Items Editor]], [[Sword and Shield Troubleshooting]]
