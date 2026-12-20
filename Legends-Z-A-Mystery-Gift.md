# Legends Z-A Mystery Gift

Use **Mystery Gift** to offer local rewards or control access to Diancie, Mewtwo, and Mega Garchomp Z. To change gifts you receive from characters, see [in-game gifts](Legends-Z-A-Gift-Pokemon-Editor).

Local delivery is experimental. It replaces the Internet and code options in Mystery Gift and requires matching Legends Z-A 2.0.2 RomFS and ExeFS. Back up your save first. Event access alone uses RomFS and is also available for ZA Recomp.

## Make Diancie available after Main Mission 28

1. Open **Mystery Gift**, choose **Start Editing**, and select Diancie.
2. Leave **Event access** on **Original** so the event still requires the gift.
3. Under **Distribution**, select **Enable local gift**. Choose **Local list**, enter a unique code, or use both. A code takes 5 to 16 letters or digits, excluding `I` and `O`.
4. Under **Story progress**, set **Available to claim** to **After Main Mission**. Choose mission 28 under **Mission to complete**.
5. Save the changes to the session, review the output in [Changes](Changes-and-Apply), and apply it.

Repeat these steps for Mewtwo or Mega Garchomp Z if you want the same requirement. Each gift has its own setting. Until the player completes the mission, the gift stays hidden and the code cannot redeem it. The game checks progress again before delivery. Claiming a gift leaves the mission itself unchanged.

## Create a custom reward

Add a gift and choose a pokemon, items, clothing, or money. Set the title, reward, and distribution. Choose **No mission required** or pick one of the 42 main missions, 200 side missions, 3 EX side missions, or 14 hyperspace missions.

**Event flag on claim** lets a custom gift satisfy one event's gift requirement. For example, choose Mewtwo if you want a custom item bundle to unlock that event. Include any Mega Stones in the reward yourself. The original three gifts keep their own flags and rewards. A failed claim leaves the flag unchanged. If the bag or wallet lacks room, the player can make space and try again.

## Control access to an event

| Event access | Effect on a new start |
| --- | --- |
| Original | The game checks the gift flag. |
| Open without gift | The player can start without claiming the gift. This does not award the items. |
| Block new starts | The event stays closed even if the player has the gift flag. |

These settings control new starts. They leave the claim requirement on the gift itself intact. Opening the Mega Garchomp Z distortion still requires the game's other story, DLC, and victory conditions. For ZA Recomp, only the event access settings are available.

## Claim IDs and file formats

The library holds up to 128 entries. The list, code, and variants of one gift share a single claim per save. Disabling the gift or changing its mission requirement preserves past claims. Removing a gift reserves its ID. An ID shared with another mod or an official gift can prevent a claim.

* Export the library as JSON to keep distribution, mission requirements, and event flags. Importing a library replaces the draft and preserves reserved IDs.
* Use an individual `.wa9` card to transfer just the reward. Set the distribution and progress rules in the receiving project.
* Local delivery uses `subsdk8` and `main.npdm`. Review conflicts with other ExeFS mods before applying. KM Editor can upgrade a recognized earlier receiver while keeping existing claim IDs.
