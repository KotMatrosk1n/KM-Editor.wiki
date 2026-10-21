# Held Item Chance

Held Item Chance chooses three possible held items and separate normal and boosted chances for each Pokemon and form in Sword and Shield 1.3.2. You can also set global percentages and then add individual exceptions. Open **Advanced Editors > Held Item Chance** after validating your project.

## How To Use It

1. Find a Pokemon with the same ID, Name and Types selector used in the Pokemon editor. Search accepts names, IDs, forms and types.
2. Start editing and choose an item for each of the three slots. None leaves that slot empty.
3. Enable custom chances or edit a percentage to enable them automatically. Enter whole percentages from 0 through 100.
4. Keep each normal and boosted group at or below 100, then stage and review the changes before applying.

The remainder gives no item. Selecting an empty slot also gives no item. Boosted chances apply when the lead Pokemon has Compound Eyes or Super Luck. The editor does not add other triggering abilities or more than three item slots.

**Restore default chances** removes only the selected Pokemon's rate override. It preserves the three item choices and every other Pokemon's rates.

## Global Chances

Expand **Global chances** above the Pokemon search. Set normal and boosted percentages for slots 1, 2, and 3, then choose **Stage global chances**. Each set uses whole values from 0 through 100 and must total at most 100.

Global staging replaces installed individual overrides, pending chance edits, and existing local chance drafts. It does not change held item choices, item drafts, encounters, or unrelated editor edits. Changes and History identify this replacement explicitly.

You can customize an individual Pokemon immediately afterward, even before Apply. Staging global chances again replaces those current exceptions again. Newer drafts entered while an earlier stage is running remain intact, and failed staging keeps its input.

For example, stage global normal chances of 40, 10, and 0, then give one Pokemon custom chances of 80, 10, and 0. Review applies the global fallback and that individual exception together. Reapplying the same global percentages can still clear existing custom chances even when the six global numbers do not change.

Global fallback keeps the matching item shortcut described below. An individual custom override uses literal percentages instead.

## Example

Choose a common item in slot 1, a rare item in slot 2 and None in slot 3. Normal chances of 40, 10 and 0 give 40% common, 10% rare and 50% no item. Boosted chances of 70, 20 and 0 give 70% common, 20% rare and 10% no item.

If slot 3 instead has a 10% chance while still empty, that 10% also produces no item. A Pokemon receives only one held item from a roll.

## Shared Items And Per Pokemon Rates

The three item IDs belong to the Pokemon's personal record and are shared across encounter locations. Changing them here, in [Pokemon Editor](Pokemon-Editor) or in [Wild Encounters](Wild-Encounters-Editor) edits the same source values. The percentages are keyed by species and form in the executable policy.

```mermaid
flowchart LR
    A["Selected species and form"] --> B["Three item IDs in personal data"]
    A --> C{"Custom chances enabled?"}
    C -->|Yes| D["This species and form's six percentages"]
    C -->|No| E["Inherited global percentages and stock shortcut"]
    B --> F["One held item roll"]
    D --> F
    E --> F
```

Pokemon without an override inherit the current global rates. Stock rates are 50, 5, and 0 for normal rolls, and 60, 20, and 0 for boosted rolls. Restore default chances returns the selected Pokemon to the current global setting, not necessarily the stock numbers. Existing global API and YAML edits remain supported without clearing individual overrides unless replacement is explicitly requested.

The stock picker has a shortcut: matching items in slots 1 and 2 guarantee that item, ignoring the percentages. If both are empty, it gives no item even when slot 3 is filled. Pokemon with custom chances bypass that shortcut and use their percentages literally. If two custom slots contain the same item, their roll chances contribute to that item's total chance. Explicit held items assigned by special encounters can still take priority over this picker.

## Stored Values And Output

Item edits use the existing personal record writer. Rate edits use guarded hooks and a sorted species/form table in `exefs/main`, supporting up to 2,048 custom entries without executable section growth. Each entry stores three normal and three boosted percentages. The writer verifies the edition, original picker, complete hook set, table links, keys and totals. An incomplete or foreign patch is rejected.

A combined item and rate change stages atomically through [Changes and Apply](Changes-and-Apply). The review binds both personal data and executable sources. Restoring the last rate override removes its owned table and hooks while preserving independent executable edits and any retained global setting.

[Editable YAML Game Dumps](Editable-YAML-Game-Dumps) exports the rates in `heldItemChance`: per Pokemon records have integer `custom_rates` values of `0` or `1` and six named percentage fields, alongside the legacy global record. Item IDs remain in the Pokemon category. A valid import cannot replace an independently staged rate edit silently.

## Compatibility

An installed [Gameplay Settings](Gameplay-Settings) package uses a separate combined executable. Refresh and upgrade that package after applying or restoring held item chances. [Mod Merger](Mod-Merger) treats the complete held item policy as one coherent owner so conflicting rates cannot produce an invalid total or mismatched hook table.

These controls are specific to Sword and Shield. They do not change another game family's encounter rules.
