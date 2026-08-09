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

## Example

In Unlimited mode, the reserved executable route allows the item to perform its supported level-up behavior without the story cap ladder. In Story Limits mode, the selected progression values are written as a coordinated set. Switching modes restages the owned behavior; it does not create a second item or claim another Bag Hook slot.

## What It Writes

- A Royal Candy item record based on Rare Candy behavior.
- Singular and plural item-name entries for the discovered language tables.
- The Bag Hook slot 1 startup grant.
- Reserved executable routes for use, ownership, quantity, and optional story limits.
- Rare Candy substitutions for all 29 verified vanilla Exp. Candy XL sources: one Max Lair shop entry, 18 Raid Bonus Rewards entries, and 10 hidden overworld pickups.

The item hash-to-index source is preserved byte for byte. Current output can repair older filtered generated copies when the clean full base table is available.

## Ownership Map

```mermaid
flowchart TD
    A["Royal Candy installation"] --> B["Item record and localized names"]
    A --> C["Bag Hook slot 1"]
    A --> D["29 acquisition substitutions"]
    A --> E["Owned executable routes"]
    E --> F{"Selected mode"}
    F -->|"Unlimited"| G["Uncapped supported behavior"]
    F -->|"Story Limits"| H["Progression cap ladder"]
```

All four ownership domains must describe the same installation. This is why a mixed or partial state is diagnosed instead of being treated as a normal variant.

## Item Table Representation

Royal Candy uses Rare Candy item ID `50` as its behavior template, but it does not simply overwrite whatever raw row item ID `1128` currently points to. `item.dat` has an item-index table and a separate raw-row bank. Installation:

1. Builds a Royal Candy-shaped row from the Rare Candy behavior.
2. Appends one unique `0x30`-byte raw row.
3. Increments the raw-row count.
4. Redirects item ID `1128` to that appended row in the item-index table.

The row uses the supported level-up and Pokemon-targeting behavior, key-item-style bag metadata, and the matching use, sprite, and sort data. The companion `item_hash_to_index.dat` is a preservation surface, not spare allocation space. Its selected source bytes are copied exactly; recognized older filtered output can be repaired from the complete clean base table.

## Text And Acquisition Ownership

Item ID `1128` has both singular and plural name entries. Plural-classified `itemname` tables receive `Royal Candies`; the other discovered item-name tables receive `Royal Candy`. This distinction is what lets a quantity prompt use the new plural instead of the original item name.

In the base data, item ID `1128` is Exp. Candy XL. Royal Candy reserves that ID, so installation replaces each of the 29 verified vanilla acquisition occurrences with Rare Candy ID `50`:

| Source family | Occurrences |
| --- | ---: |
| Max Lair shop | 1 |
| Raid Bonus Rewards | 18 |
| Hidden overworld pickups | 10 |

Reapply is idempotent: a recognized already-substituted occurrence stays Rare Candy. Uninstall restores an occurrence to item ID `1128` only while it still contains the Rare Candy value owned by this feature. A custom third value is preserved as a conflict.

## Executable Behavior

Royal Candy owns separate `main.text` route families for medicine UI, party targeting, item capability, bag use, quantity state, consumption, and allowed-consumable handling. Virtual ownership and count helpers let the active item follow the supported reusable multi-use path without requiring the save's physical quantity to mirror that runtime presentation.

Story Limits extends the same feature family with the story cap gate, quantity clamp, and inventory-clamp bypass. It is not a second hook that can coexist with Unlimited. The item text, base executable signature, and optional story-limit signature must all identify one variant.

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
