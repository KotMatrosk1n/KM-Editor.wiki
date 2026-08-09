# Legends Z-A Dex Layout

Dex Layout is an advanced editor for the membership, order, and size of the Regular and Hyperspace Pokédexes. It can move one species to an exact displayed number, shift the entries between, and change the boundary between both lists.

## Before You Start

* Select Legends Z-A and validate the project.
* Configure clean Base RomFS and Base ExeFS sources, the Support Folder, and a writable Output Root.
* Finish or discard pending work from another editor. Dex Layout uses an isolated edit session.
* Keep **Present In Game** changes separate. Dex Layout reorganizes the 364 mapped species but does not add a new personal row to either Pokédex.

The verified vanilla layout contains 232 Regular entries and 132 Hyperspace entries. Every present form of a species receives the same placement.

## Mental Model: One Order, One Boundary

Dex Layout treats the two Pokédexes as one contiguous 364-species order with a movable boundary. Species before the boundary belong to the Regular Pokédex. Species after it belong to the Hyperspace Pokédex and restart their displayed numbering at 1.

```mermaid
flowchart LR
    A["Global species order: 364 entries"] --> B["Regular boundary"]
    B --> C["Regular Pokédex: positions 1 through R"]
    B --> D["Hyperspace Pokédex: positions 1 through 364 - R"]
```

In the vanilla layout, `R = 232`. Resizing Regular to 240 therefore makes Hyperspace 124 and moves the next eight species across the boundary without changing their global relative order.

## Move An Entry

1. Open **Advanced Editors > Dex Layout** and choose **Start Editing**.
2. Select an entry from either Pokédex.
3. Choose the destination Pokédex and exact displayed number.
4. Read the Move Preview, then choose **Stage Move**.

The selected species moves to the requested number and every intervening entry shifts automatically. A same-Dex move keeps both sizes unchanged. A cross-Dex move changes membership and adjusts each size by one.

For example, moving Regular entry 10 to Regular entry 3 places the selected species at 3 and shifts the old entries 3 through 9 down by one. It does not swap only entries 3 and 10. Use the Pokemon Editor's **Swap** control when that pairwise exchange is what you want.

Moving one Regular entry to Hyperspace decreases the Regular size by one and increases the Hyperspace size by one. The reverse move does the opposite. KM Editor calculates the resulting displayed numbers after the membership change, then previews the exact shift before staging.

The destination must be an existing position or the valid next position created by a cross-Dex move. Dex Layout keeps both lists contiguous and assigns every slot exactly one owner.

## Resize Both Pokédexes

Regular Dex Size and Hyperspace Dex Size are linked. Enter a whole number from 1 through 363 in either box and KM Editor calculates the other size so both always total 364.

The Resize Preview lists every species that will cross the boundary before you stage anything. Resizing preserves the complete global species order. Entries that remain in Hyperspace are renumbered from 1 after the boundary moves.

Choose **Stage Resize** only after the proposed sizes and membership list match what you intend.

### Resize Example

Starting from 232 Regular and 132 Hyperspace entries:

| Requested Regular size | Calculated Hyperspace size | Boundary effect |
| ---: | ---: | --- |
| `240` | `124` | First 8 current Hyperspace species move to the end of Regular. |
| `220` | `144` | Last 12 current Regular species move to the start of Hyperspace. |

The preview lists those species before the resize is staged. No species is duplicated or dropped; the global order remains a permutation of the same 364 owners.

## Regular Entries And Seen Or Caught Totals

The final visible Regular Dex number and the full Number Seen or Number Caught total do not always match. Hoopa and Volcanion remain numbered entries when they are in the Regular Dex, but the game excludes them from those two counters.

A Regular Dex with 363 visible entries can therefore report 361 Seen and 361 Caught when both excluded species are present. Dex Layout shows the visible Regular entry count and the expected full Seen or Caught total separately so this difference is visible before staging.

## Swap Versus Dex Layout

The Pokemon Editor keeps its occupied-slot **Swap** control. Use Swap when you want to exchange two existing entries directly without shifting the entries between them. That action can remain in an ordinary Pokemon edit session.

Use Dex Layout for an exact-number move, a cross-Dex shift, or a size change. Dex Layout changes cannot share an edit session with unrelated pending editor domains.

## Stage, Review, And Output

A local move or resize draft must be staged or reset before leaving the page. After staging, choose **Open Changes**, then review the exact targets before selecting an output mode.

| Output mode | RomFS result | ExeFS result |
| --- | --- | --- |
| Standalone | Writes below `romfs/` and updates the descriptor when required. | Writes standard `exefs/main` when the Regular boundary changes. |
| Trinity Mod Manager | Places the RomFS source inside `trinity-mod-manager-romfs/`. Add only that inner folder to Trinity Mod Manager. | Writes standard `exefs/main` at the Output Root when the boundary changes. Install the generated RomFS beside that ExeFS output. |
| Trinity Bypass | Writes below `romfs/` without a descriptor. | A boundary change requires an existing compatible layered `exefs/main` and composes onto it. |

The output choice changes RomFS packaging only. A required executable change always uses standard `exefs/main`. KM Editor reviews the RomFS and ExeFS targets together, preserves unrelated executable bytes, and rolls back the coordinated write if promotion fails.

## Return To Vanilla

**Return to Vanilla** stages the exact verified 232 Regular and 132 Hyperspace sizes, membership, and species order. It does not write output immediately. Open Changes, review the restoration, and choose the output mode that matches your project.

If the effective layout already matches vanilla, KM Editor clears matching pending Dex Layout values instead of creating unnecessary output.

## Safety And Limits

KM Editor requires a complete mapped placement and verifies current and clean base sources before changing the Regular boundary. Malformed, ambiguous, unsupported, or changed-after-review sources block output instead of being guessed.

Same-Dex exact moves can remain available when executable-backed cross-Dex moves and resizing are unavailable. Ordinary Pokemon fields and the occupied-slot Swap remain available when only advanced layout verification is blocked.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Changes and Apply]], [[Project Setup]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
