# Legends Z-A Mystery Gift

Use **Mystery Gift** to offer local rewards or control access to Diancie, Mewtwo, and Mega Garchomp Z. To change gifts you receive from characters, see [in-game gifts](Legends-Z-A-Gift-Pokemon-Editor).

Local delivery is experimental. It replaces the Internet and code options in Mystery Gift and requires matching Legends Z-A 2.0.2 RomFS and ExeFS. Back up your save first. Event access and the side mission story settings use RomFS. ZA Recomp supports these event edits without local delivery.

## Offer Diancite after Main Mission 28 and open the mission after 42

1. Open **Mystery Gift**, select **Start Editing**, and choose Diancie.
2. Leave **Event access** on **Original** so the mission requires the gift.
3. Under **Distribution**, enable the local gift. Choose **Local list**, enter a unique code, or use both. Codes take 5 to 16 letters or digits, excluding `I` and `O`.
4. Set **Available to claim** to **After Main Mission** and choose mission 28.
5. Set **Side mission available** to **After Main Mission** and choose mission 42.
6. Save to the session, review the output in [Changes](Changes-and-Apply), and apply.

Before mission 28 is complete, the list hides the gift and the code cannot redeem it. After 28, players can collect Diancite. To start the side mission, they must complete 42 and have the gift flag. Players who reach 42 first can still claim the gift afterward.

Mewtwo has the same two controls. Existing projects retain each side mission's original story requirement until you change it. Mega Garchomp Z has a claim requirement and separate distortion conditions.

## Create a custom reward

Add a gift and choose a pokemon, items, clothing, or money. Set the title, reward, and distribution. Choose **No mission required** or pick one of the 42 main missions, 200 side missions, 3 EX side missions, or 14 hyperspace missions.

**Event flag on claim** lets a custom gift satisfy one event's gift requirement. For example, choose Mewtwo if you want a custom item bundle to unlock that event. Include any Mega Stones in the reward yourself. The original three gifts keep their own flags and rewards. A failed claim leaves the flag unchanged. If the bag or wallet lacks room, the player can make space and try again.

## Control access to an event

| Event access | Effect on a new start |
| --- | --- |
| Original | The player must meet the story requirement and have the gift flag. |
| Open without gift | The story requirement still applies. The player can start without the flag and claim the gift separately. Opening the mission gives no items. |
| Block new starts | The player cannot start, even with the flag and the required mission complete. The gift remains claimable under its own rules. |

For example, if a player already started Diancie's mission, **Block new starts** lets that player finish it and receive its rewards. A player who only collected Diancite cannot begin it. Changing the setting later allows new starts again.

The side mission selector updates the selected requirement in `ik_event/bin/quest/sub_quest.bin` and preserves unrelated quests. A mission cannot require its own completion or depend on another mission that requires it in return. Opening Mega Garchomp Z still respects the game's other story, DLC, and victory conditions.

## Claim IDs and file formats

The library holds up to 128 entries. The list, code, and variants of one gift share a single claim per save. Changing a code, reward, or requirement does not clear the claim.

| Action | What happens to the ID |
| --- | --- |
| Delete a new gift before its first Apply | The ID becomes available immediately. |
| Apply a gift, even a disabled one | The project reserves its ID. |
| Delete an applied gift and apply the removal | The project retires its ID to prevent accidental reuse. |
| Release a retired ID and apply | The project can assign the number again. Saves keep their previous claims. |

Open **Advanced ID Management**, check the available and retired counts, and confirm the retired number you want to release. Stage the release and apply it before reusing the number. Importing a library cannot release an ID.

For example, reuse a retired ID if it only reached a disposable test save. If players already claimed a gift with that ID, use a fresh ID so they can claim the new reward too. A claim from another mod or an official gift with the same ID can also prevent redemption.

* Export the library as JSON to keep distribution, mission requirements, and event flags. Importing a library replaces the draft and preserves reserved IDs.
* Use an individual `.wa9` card to transfer just the reward. Set the distribution and progress rules in the receiving project.
* Local delivery uses `subsdk8` and `main.npdm`. Review conflicts with other ExeFS mods before applying. KM Editor can upgrade a recognized earlier receiver while keeping existing claim IDs.
