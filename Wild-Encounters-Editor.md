# Wild Encounters Editor

This page covers Sword and Shield route, Wild Area, weather, surfing, flying, fishing, tree, Symbol, and Hidden encounter tables.

## Before You Start

Validate the correct game. Sword and Shield have separate vanilla availability maps, and a condition shown for one version may be absent in the other.

## How To Use It

1. Open **Encounters & Pokemon Sources > Wild Encounters**.
2. Select a location, then choose Symbol or Hidden and an available condition.
3. Select a slot and edit species, form, probability, or level range.
4. Continue editing other slots or records as needed, then choose **Stage Encounter Changes** once and review the batch in [[Changes and Apply]].

Choose a named form in the Form picker. For example, an enabled restored Charizard can show **Mega X** and **Mega Y** as distinct choices. The selected slot updates its form label and sprite as soon as the draft selection is valid.

## Drafts And Batch Staging

Edit several records or slots before choosing **Stage Encounter Changes**. The action includes retained encounter drafts outside the current selection and submits shared fields once. Invalid or unavailable drafts prevent partial staging; correct them and try again. Successful staging clears only the submitted values and preserves newer input.

Copy and paste remain drafts until staged. Slot cards, species names, sprites, levels and probabilities reflect valid draft values immediately. Pasting into a focused slot uses that destination and preserves fields outside the clipboard selection. Field ownership remains specific to this game.

## Example

If a condition has two active slots weighted 60 and 40, clearing the 40-weight slot leaves an invalid active total until you redistribute that probability. Copying the edited level range to all conditions changes only compatible tables that actually exist for the selected version.

## Important Behavior

- Empty vanilla placeholder subtables are hidden instead of presented as real encounters.
- **Apply to All Conditions** copies the selected level changes to every available condition in the current encounter table.
- **Apply to Symbol** and **Apply to Hidden** copy compatible slot values only where a matching condition exists.
- **Clear Slot** writes species `0`, form `0`, and probability `0` for a Sword or Shield slot.

The edited probability table must still form a valid total. Clearing a weighted slot usually means redistributing its weight.

## Table Hierarchy

```mermaid
flowchart TD
    A["Location"] --> B["Symbol encounters"]
    A --> C["Hidden encounters"]
    B --> D["Available weather or method condition"]
    C --> E["Available weather or method condition"]
    D --> F["Weighted Pokemon slots"]
    E --> G["Weighted Pokemon slots"]
```

Copy actions traverse this hierarchy only where a compatible destination exists. They do not create missing vanilla condition tables.

## Archive Members

Wild encounter members live inside `romfs/bin/archive/field/resident/data_table.gfpak`:

| Game | Symbol member | Hidden member |
| --- | --- | --- |
| Sword | `encount_symbol_k.bin` | `encount_k.bin` |
| Shield | `encount_symbol_t.bin` | `encount_t.bin` |

Each slot stores species, form, weight, minimum level, and maximum level inside its condition table. A touched table must have ordered level bounds, no active weight on an empty species, and a valid total. Multi-condition actions build one atomic archive-member update so a later invalid destination does not leave earlier tables staged.

## Output And Safety

Multi-slot copy operations use atomic staging. KM Editor validates level pairs, probability totals, and empty weighted slots before output.

## Held Items

Open **Wild Held Items** alongside the other groups for the selected slot. Stage any change to the slot's species or form first so the selectors target the new identity.

Three searchable item selectors edit the selected species and form's shared personal record. Choosing the same identity elsewhere uses those same items, and changing an item here also affects the Pokemon editor. [Held Item Chance](Held-Item-Chance) supplies the effective or staged normal and boosted percentages for that identity.

These choices are not three simultaneous items. One slot is rolled, and its empty value or the unassigned percentage gives no item. Custom rates and inherited stock rates differ when the first two item slots match. Explicit special encounter item assignments can bypass the picker. See the Held Item Chance guide before balancing duplicate or empty slots.

## Common Problems Or Limits

- **A weather or fishing tab is absent:** that condition is empty or unavailable in the selected game's vanilla table.
- **Copy skipped a condition:** no compatible destination table exists.
- **Validation rejects the table:** check the probability total and min/max levels.
- **The wrong encounters appear:** validate paths after changing Output Root.

Related: [[Pokemon Editor]], [[Static Encounters Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
