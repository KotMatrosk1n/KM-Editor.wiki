# Weatherman

Give players a choice of nine weather conditions across the Wild Area. Use a Sword or Shield 1.3.2 project with its original Base ExeFS.

1. Open **Advanced Editors > Weatherman** and select **Start Editing**.
2. Choose **Only Motostoke**, **Only Hammerlocke**, or **Both Locations**. Facing the stairs, look to the right at Motostoke and to the left at Hammerlocke.
3. Set **Price per change** and **Duration**. Stage the change and open **Changes > Review and Apply**.

For free changes that last half an hour, enter a price of 0, 0 hours, and 30 minutes. Both entrances share the price, weather, and timer. Buying another change restarts the timer. The normal forecast returns when time runs out or the game closes.

## Choices and limits

Players can choose None, Overcast, Rain, Thunderstorm, Intense Sun, Snow, Snowstorm, Sandstorm, or Heavy Fog. Backing out of either menu page or declining the offer costs nothing.

| Setting | Default | Allowed values |
| --- | --- | --- |
| Price | 5,000 | Whole amounts from 0 to 9,999,999. A price of 0 skips the balance check and payment. |
| Duration | 1 hour | 1 minute to 24 hours. Use 0 minutes at 24 hours. |

Resetting the price keeps the duration and vice versa. Older location-only settings use the defaults.

## Files and conflicts

* **Location** changes `a_wr0101.bin` inside `placement.gfpak`. The editor checks visible and conditional NPCs. If Diagnostics reports an occupied spot, choose the other entrance or move the conflicting NPC first.
* **Price** changes the payment in `campking.amx` and the offer in `sub_event_135` across ten languages. Both NPCs use the same conversation. The Camping King keeps his original interaction.
* **Duration** changes the timer in `exefs/main`. The game keeps the current choice and expiry in memory. Changing only the duration on a complete installation leaves placements, dialogue, and payment alone.

**Restore to Vanilla** removes the Weatherman while preserving unrelated edits to shared files. If files change between staging and applying, review the plan again.

See also [Sword and Shield Overview](Sword-and-Shield-Overview) and [ExeFS Patches](ExeFS-Patches).
