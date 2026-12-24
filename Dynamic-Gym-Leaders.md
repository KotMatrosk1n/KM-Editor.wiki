# Dynamic Gym Leaders

Let players pick the Gym Mission and opponent in Stow-on-Side and Circhester in either Sword or Shield.

1. Open **Advanced Editors > Dynamic Gym Leaders** and select **Start Editing**.
2. Select **Player choice** and stage the change.
3. Open **Changes** and select **Review and Apply**. To give all four leaders custom rewards, open [NPC Item Gift](NPC-Item-Gift) after applying.

## Where players choose

| Town | Who offers the League Cards | Sword default | Shield default |
| --- | --- | --- | --- |
| Stow-on-Side | Opal after the battle with Hop | Bea | Allister |
| Circhester | Hop in the stadium lobby | Gordie | Melony |

The two choices are independent. For example, a Sword player can take Allister's card, play his Gym Mission, and still choose Gordie in Circhester. Stadium exteriors, lobbies, and badge artwork stay with the player's game. Leaving a challenge returns the player to the lobby they entered.

## How registration works

The receptionist checks the two regular League Cards for that town. Exactly one card selects its leader. Both cards or neither card give the game's default leader. Keep this in mind if your mod grants League Cards early.

The editor changes event scripts and dialogue in RomFS. The prompts use the game's leader names in all ten text languages. Compatible edits to dialogue, NPC Item Gift, and Trainer Whiteout are preserved.

Select **Original leaders** and apply to restore the normal routes and NPC Item Gift list. Assigned items and quantities for all four leaders are retained. The editor removes an output file only when it matches the original again.

See also [Sword and Shield Overview](Sword-and-Shield-Overview) and [Changes and Apply](Changes-and-Apply).
