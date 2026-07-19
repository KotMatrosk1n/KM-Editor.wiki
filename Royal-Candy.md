# Royal Candy

Royal Candy is a coordinated Sword and Shield feature that creates a reusable level-up item. It combines item data and text, [[Bag Hook]] slot 1, verified acquisition substitutions, and reserved executable behavior.

## Before You Start

1. Validate clean Base RomFS, matching Base ExeFS, and a writable Output Root.
2. Install [[Bag Hook]].
3. Back up the save and plan to keep Royal Candy installed for that playthrough.

Royal Candy uses item ID `1128`, Bag Hook slot 1, and quantity 1. [[Starting Items]] uses slots 2 through 20 and remains separate.

## How To Use It

1. Open **Advanced Editors > Royal Candy**.
2. Choose Unlimited or Story Limits.
3. Configure the supported story cap ladder when using Story Limits.
4. Stage, review, and apply the complete plan.

The Story Limits view uses the selected game's progression labels, including the version-specific fourth Gym leader.

## What It Writes

- A Royal Candy item record based on Rare Candy behavior.
- Singular and plural item-name entries for the discovered language tables.
- The Bag Hook slot 1 startup grant.
- Reserved executable routes for use, ownership, quantity, and optional story limits.
- Rare Candy substitutions for all 29 verified vanilla Exp. Candy XL sources: one Max Lair shop entry, 18 Raid Bonus Rewards entries, and 10 hidden overworld pickups.

The item hash-to-index source is preserved byte for byte. Current output can repair older filtered generated copies when the clean full base table is available.

## Output And Safety

Royal Candy recognizes Unlimited, Story Limits, mixed, partial, and foreign states. It refuses to combine disagreeing text and executable signatures. Reapplying the same installation keeps the 29 owned acquisition sources stable without duplicating changes and refreshes recognized older Royal Candy output.

Removal clears only slot 1, restores only verified Royal Candy text, acquisition, and executable ownership, and preserves Starting Items plus other supported hooks. An acquisition row is restored to Exp. Candy XL only when it still contains the Rare Candy value owned by Royal Candy. Whole RomFS files are never deleted merely because Royal Candy uses that path.

Removing the feature does not undo inventory or progression already stored in a save.

## Common Problems Or Limits

- **Staging says Bag Hook is missing:** install or repair Bag Hook first.
- **Slot 1 is occupied:** resolve the conflicting grant before installing.
- **Item text and behavior disagree:** keep the current Output Root as a backup, validate a fresh empty root, then install one variant.
- **The bag still names Exp. Candy XL:** confirm every singular and plural text output is loading.
- **A vanilla source still grants Royal Candy:** stage the current Royal Candy installation again so all verified acquisition substitutions are included.
- **The item is present but unusable:** the item record and executable use routes must both be current.

Related: [[Bag Hook]], [[Starting Items]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
