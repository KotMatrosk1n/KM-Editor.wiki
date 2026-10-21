# Shaking Trees

Shaking Trees edits Sword and Shield's ordinary berry tree item pools, shared Pokemon encounters, and global shaking rules. It covers 73 trees and 33 encounter areas. The separate giant Dyna Tree Hill event is outside this editor.

## How To Use It

1. Validate the project and open **Advanced Editors > Shaking Trees**.
2. Select **Start Editing**, choose a tree, and edit its existing item slots and percentages.
3. Review its shared encounter area before changing Pokemon, forms, odds, or levels.
4. Adjust global risk, loss, or quantity rules as needed. Inspect the probability preview, then stage, review, and apply.

Several trees can share an encounter area. Editing that area's Pokemon affects every tree using it. Search does not change the current selection, so confirm the selected tree and area before staging.

## Search By Drop Item

Search matches item names as well as tree and encounter information. Only an item in a slot with a positive drop chance makes a tree match that item. The search follows the current draft, so changing a slot can change the results before Apply.

For example, searching for Leftovers finds trees that can actually draw it, not trees with an inactive zero chance slot. Clear the search to inspect all trees again. Filtering does not move the selected tree or change the shared encounter area.

## Rules And Probabilities

Quantity is an inclusive range within 1 through 3. A fixed count such as 2 to 2 is supported. Three is the native temporary item buffer limit, and total possible accumulation is bounded to 255. The editor rejects settings beyond those storage limits.

Starting risk and risk increments determine the encounter risk across shakes. The loss threshold uses 101 possible outcomes. The preview distinguishes the chance of an encounter on the next shake from the cumulative chance of reaching that shake safely. Item probabilities are conditional on a successful shake, and duplicate slots for one item are combined.

For example, changing a tree's item weights does not change its shared encounter species. Changing an area's species does not change nearby trees' item pools. Choosing a fixed quantity of two changes the number of draws while preserving the native random state transition.

## Sources And Write Scope

| Source | Owned data |
| --- | --- |
| `romfs/bin/archive/field/resident/placement.gfpak` | Selected existing `BerryTree` item references and probabilities; placement transforms remain independent. |
| `romfs/bin/archive/field/resident/data_table.gfpak` | Selected area's subtable 9 in `encount_k.bin` for Sword or `encount_t.bin` for Shield. |
| `romfs/bin/script/amx/kinomi_tree.amx` | Five verified operands controlling the supported risk and loss rules. |
| `exefs/main` | Quantity logic at the verified 1.3.2 routine; item pool edits alone do not require executable output. |

Tree identity combines placement member, zone ID, and actor hash. Encounter identity uses the stored zone. Current readable output takes precedence over base data. Existing vector structures, unrelated archive members, placement fields, and unowned script instructions are preserved.

In a combined session, Pokemon availability, Placement, and Encounters changes are composed before the final tree validation. Conflicting staged values for one shared field are rejected. Restored species are available when their restoration is staged or installed and the selected form is supported.

Waiting, daily refresh, rustle bands, and the giant tree event are not new controls in this editor. The visible preview explains the supported shaking rules; it does not simulate every game script or certify every gameplay encounter.

Related: [Wild Encounters Editor](Wild-Encounters-Editor), [Placement Editor](Placement-Editor), and [Restore Missing Pokemon](Restore-Missing-Pokemon).
