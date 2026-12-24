# Royal Gift And Mystery Gift

Create badge rewards with **Royal Gift** or code gifts with **Mystery Gift** in Sword and Shield. Both editors are under **Advanced Editors** and require a supported 1.3.2 Base ExeFS.

## Set Up A Gift

1. Open the editor for the mode you want players to use.
2. Add a Pokemon to a badge pool or create a code gift. Set its form, level, and any other attributes you want to control.
3. Select the receiving mode, then stage the changes. Review the files in [Changes and Apply](Changes-and-Apply) and apply the plan.
4. Open the matching gift entry from the game's main menu.

The two editors share a catalog. Only one receiving mode is active at a time, and switching modes retains both sets of definitions. Use [Gift Pokemon](Gift-Pokemon-Editor) to change existing scripted gifts.

## Royal Gift

The default is **one Royal Gift per save**. The current badge count selects the pool, from zero through eight. A player who claims at zero badges cannot claim again after beating Milo. The receiver checks all nine saved receipts, including claims made with older versions of your mod.

Enable **Allow one gift at each badge count** to give players up to nine rewards on one save. Each badge count has its own receipt. Players who reach two badges without claiming at one badge have missed the one-badge pool.

Each pool supports up to 14 Pokemon. A populated pool must total exactly 100 percent, and an entry can use up to two decimal places. A zero percent entry stays in the pool definition and is excluded from the draw. For example, a two badge pool with a 75 percent entry and a 25 percent entry draws one of those Pokemon when the player requests their reward at two badges.

Choose **Get a Royal Gift** to start the receiving animation. It reveals the pokemon during the animation. The first request for a badge count in the current game session makes the weighted draw, and a repeat request during that session uses the same result. When the gift finishes, follow the on-screen prompts to return. If you see the already claimed message, dismiss it and press B to leave Royal Gift.

## Mystery Gift

The catalog supports up to 128 configured gifts. Each code must be unique and contain 5 through 16 letters A through Z or digits 0 through 9. Codes made entirely of zeroes are invalid. The game accepts either case when matching the code.

Open the custom Mystery Gift entry to redeem a code offline. The official internet option remains available.

Turn on **Once per save** for a single claim. Claim history follows the gift's identity when you change its code, edit its Pokemon, or reorder the list. A deleted identity stays reserved. The catalog can allocate up to 200 code gift identities over its lifetime.

## Moves for both gift modes

Leave the special move blank to use up to four moves from the project's learnset for that species, form, and level. Eggs use level 1. Choosing a special move gives the pokemon **only that move**. If the learnset has no eligible moves, check the form, level, and learnset or choose a special move before staging.

## Repair An Existing Receiver

1. Open the gift editor for the installed mode and select **Start Editing**.
2. Select **Check Integrity**. Review the receiver and gift card repair in **Changes**.
3. Select **Review and Apply**. You can include a staged [restoration repair](Restore-Missing-Pokemon#repair-an-existing-restoration) in the same plan.

The repair keeps pools, odds, codes, and saved claims. It updates future gifts. A pokemon already in a player's party or boxes keeps its existing moves. Mystery Gift still uses **Once per save** separately for each code.

## Output And Compatibility

The catalog is at `romfs/bin/km-editor/gifts/catalog.json`. Review lists the exact receiver path. New receivers use the first available slot in `exefs`, in order from `subsdk6` through `subsdk2`. Check Integrity also recognizes older KM Editor receivers in `exefs/subsdk8`. Installation requires a compatible executable and an available supported slot. Removing the receiver preserves gift definitions and saved claim history. Compatible executable edits, including [Disable Y Comm](Disable-Poke-Jobs-and-Y-Comm), can coexist with the receiver.
