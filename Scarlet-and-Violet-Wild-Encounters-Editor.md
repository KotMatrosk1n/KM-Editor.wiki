# Scarlet And Violet Wild Encounters Editor

The Wild Encounters Editor changes existing encounter slots from:

`world/data/encount/pokedata/pokedata/pokedata_array.bin`

Scarlet and Violet organize these tables by conditions rather than by the encounter layout used in other game families.

Choose a condition group first, then edit one of its existing slots. Area, terrain, time, biome, required flag, and game availability define when the group is eligible; the slot's lot value controls its relative share inside that group.

```mermaid
flowchart LR
    A["Area and game"] --> F["Eligible condition group"]
    B["Terrain and biome"] --> F
    C["Time"] --> F
    D["Required flag"] --> F
    F --> G["Existing slots"]
    G --> H["Relative lot-weight selection"]
```

## Drafts And Batch Staging

Edit several records or slots before choosing **Stage Encounter Changes**. The action includes retained encounter drafts outside the current selection and submits shared fields once. Invalid or unavailable drafts prevent partial staging; correct them and try again. Successful staging clears only the submitted values and preserves newer input.

Copy and paste remain drafts until staged. Slot cards, species names, sprites, levels and probabilities reflect valid draft values immediately. Pasting into a focused slot uses that destination and preserves fields outside the clipboard selection. Field ownership remains specific to this game.

## Finding The Right Slot

The location browser groups related condition rows. A condition row may include:

- Area and game availability.
- Terrain, time, and biome.
- Required flag.
- Slot count and total lot weight.

The selected game's filter hides rows that belong only to the other version while keeping shared rows available. Always read the complete condition summary before editing a similar looking slot.

## Editable Slot Values

For each existing slot, KM Editor can change:

- Species.
- Form.
- Lot weight.
- Minimum level.
- Maximum level.

Resolved form labels and sprites help identify supported forms, while raw IDs remain visible for unusual or custom values.

The details panel also preserves read only technical context such as biome-specific weights, height range, linked group-spawn metadata, band group, voice class, and outbreak weight when present. These values help distinguish similar rows but are not exposed as general editable slot fields.

## Lot Weight Is Relative

Lot values are weights within the selected condition group. They do not need to total `100`. Increasing one slot changes its share relative to the other slots in that same group.

KM Editor shows both the raw lot value and its calculated share of the selected condition row's total lot weight. The share is a comparison aid, not a replacement for the stored value.

For example, if the only eligible slots have lot values `10` and `30`, their shares within that selection are 25 percent and 75 percent. Changing the first value to `30` makes the two slots equally weighted. This is not a promise that either Pokemon has that exact overall overworld spawn rate, because the condition group must first be eligible.

Some exact condition groups contain a single slot. That can be valid data, so use the condition row browser to compare nearby area, terrain, time, biome, flag, or version combinations before assuming rows are missing.

## Boundaries And Output

The editor changes mapped values on existing rows. It does not add or remove encounter slots. Staging adds changes in [[Changes and Apply]] and preserves conditions and unknown data that were not edited.

Existing loose output can be the current source. If a row differs from the clean archive, read its source layer before assuming the cache or editor is stale.

Use [[Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]] for scripted fixed Pokemon and [[Placement|Scarlet-and-Violet-Placement-Editor]] for item placement tables.
