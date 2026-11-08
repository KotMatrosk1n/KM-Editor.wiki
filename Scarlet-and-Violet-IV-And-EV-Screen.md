# Scarlet And Violet IV And EV Screen

IV and EV Screen adds four views to the Pokemon Summary stats page in Scarlet and Violet 4.0.0. It changes presentation, not Pokemon data or a save.

## How To Use It

1. Validate the selected game's source and Output Root.
2. Enable Beta Editors and open **IV and EV Screen**.
3. Start Editing, enable the views, and Stage.
4. Review and Apply using the supported output mode.
5. In game, use the existing graph control on the Summary stats page to cycle between calculated stats, raw IVs, numeric EVs, and the original EV graph.

Restore Vanilla removes the feature's generated behavior while retaining other supported edits. Ordinary Summary output does not require an emulator folder.

## Raw IVs And EVs

The IV view reads stored values without Hyper Training adjustments. This differs from Sword and Shield's [IV Screen](IV-Screen), which shows effective IVs after Hyper Training.

For example, a Pokemon with stored Attack IV 7 and Hyper Training still displays 7 in the raw IV view. Its calculated battle stat stays the same. The IV and numeric EV views show their six values alongside the corresponding radar graph, with HP centered above it. The original EV graph remains available as a separate view.

Each Summary panel retains its own display state, while the existing graph action, other footer controls, and ordinary refresh behavior remain intact.

## Scripts, Messages, And Output

The display helper composes with supported Titan Swapper, TM material visibility, and Gameplay Settings script changes. Generated captions cover all ten supported game text languages. Restoration removes only unchanged generated captions, preserving custom Text, flags, and unrelated rows.

Standalone, Trinity Mod Manager, and Trinity Bypass output are supported. The reviewed transaction owns the script and message changes together, checks their current sources, and rejects stale plans or incompatible script modifications.

An installed [Gameplay Settings](Gameplay-Settings) package contains a separate combined script and captions. Refresh and upgrade that package after applying or restoring standalone Summary views.

The editor remains Beta. It does not expose IV or EV editing, and it does not change the game's calculation rules.
