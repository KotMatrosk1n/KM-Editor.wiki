# Moves Editor

The Sword and Shield Moves editor changes move data such as type, category, power, accuracy, PP, targeting, hit behavior, secondary effects, and flags.

## Before You Start

Validate a writable Sword or Shield project. Plan any matching description change separately in [[Text Viewer]].

## How To Use It

1. Open **Editors > Moves** and search for a move.
2. Select it and review the grouped fields and source.
3. Edit the enabled values, then stage the move.
4. Review the staged update in [[Changes and Apply]].

## Filter moves

Choose **Filter** beside **Start Editing** or **Save to Session**. Set a type, category, power range, or accuracy range, then choose **Apply** in the dialog. **Reset filters** clears the choices in the dialog. Apply them to refresh the list. Filtering keeps unsaved edits. **Review Next Draft** can bring a hidden move back into view.

In Sword, Shield, Scarlet, and Violet, you can also filter by PP, priority, target, flag, and whether the move always hits. **Show only available moves** and the **Available** count use the current game's `canUseMove` value and require a move ID above zero. That excludes the empty slot even in games that mark it as enabled.

## Example

Changing a move from 80 to 90 power is a data edit to that move row. Its description does not update automatically, so any text that states the old power remains a separate [[Text Viewer]] edit. Changing a flag or secondary-effect value also cannot create runtime behavior that the battle engine does not already understand.

## Important Fields

Mapped records can include type, category, power, accuracy, PP, priority, critical stage, Max Move power, target, hit count, recoil, healing, flinch, status or effect data, stat changes, and boolean behavior flags.

Not every numeric combination is sensible in battle. KM Editor validates storage ranges, but it cannot balance the move for you.

Each move is a keyed record with scalar values, effect references, and behavior flags. The editor stages only fields whose mapping and storage range are known. A target, effect, or flag can influence how another number is interpreted, which is why technical edits should be reviewed as a group rather than as isolated labels.

## Omniboosts

For an ordinary damaging move, choose **Damage + User Stat Raise**, set the first stat slot to **All Stats**, and choose the stage amount and chance. For example, Tackle with All Stats, stage +1, and a 30 percent chance can raise the user's Attack, Defense, Sp. Atk, Sp. Def, and Speed after its damage effect. Accuracy and Evasion are excluded.

All Stats stores value `10` in the selected stat slot. **All Stats (move specific)** retains value `8` and its original scripted meaning; the two values are not interchangeable. Value `9` remains unavailable. Selecting a stat does not automatically change effect quality, targeting, chance, or effect sequence, and normal move conditions still apply.

This is an ordinary move data edit with no executable patch. Other move effects remain intact. For example, configuring False Swipe's secondary boost does not require replacing its nonlethal effect sequence.

## Move Sources

Move records are loose files under `romfs/bin/pml/waza/`. The canonical record for move ID `123` is named `waza0123.wazabin`; supported nested `.wazabin` sources are also indexed when present. Staging retains the selected source path so two records with similar labels are not collapsed into one output target.

Names come from `wazaname.dat`, descriptions from `wazainfo.dat`, and type labels from `typename.dat` in the selected message folder. Those files are lookup and display sources here. Editing the move record never rewrites them implicitly.

## Output And Safety

Only changed fields are staged. Other moves and untouched fields remain unchanged in the generated output.

## Common Problems Or Limits

- **The description is now wrong:** move text is separate data; edit it in [[Text Viewer]].
- **A move option is missing elsewhere:** unusable or placeholder moves are intentionally excluded from supported selectors.
- **A field is locked:** the field is not safely mapped for that record.

Related: [[Pokemon Editor]], [[Trainers Editor]], [[Text Viewer]], [[Sword and Shield Troubleshooting]]
