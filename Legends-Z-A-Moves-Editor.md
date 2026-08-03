# Legends Z-A Moves Editor

Moves Editor edits the Z-A runtime battle and timing records with names from the active project's text resources. The list projects the Normal Move values when present and shows Cooldown instead of PP.

## What You Can Edit

Runtime battle controls cover:

* type, damage class, power, and critical rank for each stored variant;
* HP recovery, recoil, drain, conditions, condition chance, count, and duration;
* stat changes and verified battle flags;
* shared accuracy and cooldown.

Advanced groups cover:

* charge, animation, and motion behavior;
* spawn origin, locator, offsets, and direction;
* targeting, range, and height tolerance;
* projectile counts, correction, and replacement pairs;
* effect timing and advanced battle behavior.

Numeric inputs are bounded to verified game storage and behavior ranges, while enum-like fields use closed choices. Runtime power accepts 0 through 255, accuracy accepts 0 through 100 percent, and cooldown accepts 0 through 60 seconds in 0.1-second steps. Projectile selectors use IDs found in the active project. Minimum and maximum pairs must remain ordered, and each projectile replacement requires both an original and a replacement value.

The selected row also shows source and layer information. Missing text falls back to a numbered move label so the record remains identifiable. Unsupported values remain preserved, and unsafe shapes fail closed instead of being rebuilt.

## Runtime Variants And Timing

Normal Move, Plus Move, and Boss Move keep separate battle and timing data. Boss Move is used by Rogue Mega moves and equivalent scripted boss attacks. Selecting a runtime variant shows only the timing profiles that belong to that variant.

A runtime variant can contain more than one independent timing profile. When **Timing Profile** appears, its raw timing move ID identifies the exact profile stored by the game. **Timing Row** selects a repeated row inside that profile by its occurrence. Accuracy and cooldown apply to every occurrence in the selected profile only. Editing one variant, profile, or occurrence does not silently replace another. Duplicate physical rows remain separate and preserve their original order.

## Revert A Selected Move To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage every verified battle variant, timing profile, and timing occurrence for the selected move from clean base data. The restoration includes mapped read-only values and preserves duplicate physical rows instead of reducing them to one logical record.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected move first. Unrelated pending edits remain staged, and a move that cannot be matched safely to exact verified base rows is blocked with a diagnostic.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]] · [[Trainers Editor|Legends-Z-A-Trainers-Editor]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
