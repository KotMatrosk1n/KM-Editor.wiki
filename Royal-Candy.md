# Royal Candy

Royal Candy is an Advanced Editor workflow that prepares Royal Candy item behavior for Pokemon Sword and Pokemon Shield projects. It combines RomFS item/text output, [[Bag Hook]] slot 1, and reserved `exefs/main` executable patches.

Royal Candy depends on Bag Hook. Install [[Bag Hook]] first.

## Workflow Variants

KM Editor exposes two Royal Candy variants:

| Workflow | Behavior |
| --- | --- |
| Unlimited Royal Candy | Adds Royal Candy behavior with unlimited use/decrement handling. |
| Royal Candy with Story Limits | Adds Royal Candy behavior and gates level gains by story progress. |

Both variants use Royal Candy item id `1128` and are based on Rare Candy item id `50`.

## Bag Hook Dependency

Royal Candy no longer installs Bag Hook as part of its own workflow. Bag Hook is a separate dependency so multiple editors can share the startup grant route safely.

```mermaid
flowchart TB
    A["Royal Candy workflow"] --> B["Bag Hook slot 1"]
    A --> C["item.dat item 1128"]
    A --> D["item_hash_to_index.dat preservation"]
    A --> E["Dynite Ore Trader shop cleanup"]
    A --> F["Royal Candy text"]
    A --> G["exefs/main Royal Candy regions"]
    B --> J["Startup grant"]
    C --> H["Usable Royal Candy item"]
    G --> I["Use behavior and story limits"]
```

Royal Candy uses:

- Bag Hook slot 1 only.
- Item id `1128`.
- Quantity `1`.

Royal Candy never writes Starting Items slots 2-20. If Starting Items are already installed, installing or uninstalling Royal Candy preserves them.

If Bag Hook is missing, Royal Candy staging is blocked and KM Editor tells you to install Bag Hook first.

If Bag Hook is present but marked as needing repair, Royal Candy can still be staged. During apply, KM Editor repairs the shared Bag Hook AMX layout first by moving the Bag Hook marker out of executable code and into AMX data, then writes Royal Candy slot 1.

## RomFS Outputs

Royal Candy can generate or update known Royal Candy outputs, including:

- Item data for Royal Candy item id `1128`, based on Rare Candy item id `50`.
- Item text/name entries for Royal Candy across the discovered `itemname*.dat` family.
- Max Lair Dynite Ore Trader shop data so the vanilla Exp. Candy XL listing at item id `1128` is removed while Royal Candy owns that item id.
- Bag event AMX slot payload through Bag Hook slot 1.

Other acquisition surfaces such as raid reward and placement targets may be reserved for dedicated workflows rather than written blindly by Royal Candy. The change plan explains which concrete files are being generated before apply.

## Item Data Ownership

Royal Candy's `item.dat` output is intentionally more specific than "copy Rare Candy over item 1128." Sword and Shield item tables contain an item index table and a raw item row bank. The in game Royal Candy grant depends on item `1128` resolving to a Royal Candy shaped raw row, not just on the visible item id existing.

When Royal Candy writes:

`romfs/bin/pml/item/item.dat`

KM Editor:

- Uses Rare Candy item id `50` as the behavior template.
- Shapes item id `1128` as a key item style Royal Candy record.
- Appends a unique 0x30-byte Royal Candy raw item row.
- Increments the raw row count.
- Redirects item id `1128` to the appended row in the item index table.

The Royal Candy shaped row uses price `1`, watts `0`, the key item pouch, item type `9`, Pokemon targetable use behavior, the level up flag, and Rare Candy compatible sprite, sort, and use metadata. This output is generated RomFS data owned by Royal Candy.

Royal Candy also resolves:

`romfs/bin/pml/item/item_hash_to_index.dat`

This hash table must be preserved exactly. KM Editor does not treat it as a place to allocate or normalize records. Older KM output could accidentally parse and rewrite a filtered table, shrinking the file and dropping placeholder or duplicate raw entries. Current Royal Candy apply preserves the source bytes, and if it detects that old filtered generated output while the clean full base table is available, it restores the full base hash table bytes.

A lone `item_hash_to_index.dat` override is not enough to identify Royal Candy as installed. It may be included in a reviewed cleanup/repair only when other Royal Candy signatures identify the install.

## Item Text

Royal Candy writes every discovered item name table for the selected language set. Singular files get `Royal Candy`. Files with `plural` in the filename get `Royal Candies`.

That matters because the bag quantity prompt uses a plural classified item name table. If that file is not updated, the bag can show the correct Royal Candy item header while still asking how many Exp. Candies XL to use. KM Editor treats the singular and plural text rows as Royal Candy owned output and restores only those verified rows during cleanup.

## ExeFS Outputs

Royal Candy patches:

`exefs/main`

The editor uses reserved anchors rather than loose immediate scanning. This lets KM Editor distinguish:

- Not installed.
- Unlimited Royal Candy installed.
- Royal Candy with Story Limits installed.
- Foreign or partial patch state.

Royal Candy ExeFS patches are separate from [[Catch Cap Editor]] and [[IV Screen]] ranges. They can live in the same generated `exefs/main`, but they do not own the same bytes. [[Gym Uniform Removal]] uses a separate build-ID IPS32 file and does not require Royal Candy's generated `exefs/main`.

Current Royal Candy executable output includes the bag use route, the shared consumable gate for item `1128`, the virtual item ownership helper, and the virtual item count helper. The virtual helpers make Royal Candy behave like it is owned with enough quantity for the normal multi use prompt without requiring the actual save inventory count to carry that amount.

## Reserved Royal Candy Regions

Royal Candy base behavior owns these `main.text` region families:

- Medicine UI route checks.
- Alternate medicine UI route checks.
- Party target route checks.
- Medicine capability route checks.
- Quantity state route checks.
- Bag use gate and quantity routes.
- Bag UI route.
- Equal branch route checks.
- EXP candy fixed amount upper bound edits.
- Infinite use consume quantity branch.
- Allowed consumable upper bound edit.
- Allowed consumable Royal Candy route.
- Virtual item ownership helper.
- Virtual item count helper.

The Royal Candy with Story Limits variant adds:

- Story cap use gate branch.
- Story cap quantity branch.
- Quantity clamp compare.
- Inventory clamp bypass.

These ranges are recorded in the shared reserved region ledger. Royal Candy's code cave allocation skips regions that belong to other editors, including Catch Cap caves.

No new `exefs/main` byte ranges were reserved for the June 11, 2026 startup grant repair. That fix changed Royal Candy's RomFS item data ownership and hash table preservation; the existing Royal Candy and Catch Cap Editor ExeFS reserved ranges remain the overlap boundary.

## Story Limits

Royal Candy with Story Limits uses level cap milestones tied to story progress. The editor exposes supported cap values through the workflow and validates the selected values before staging.

Sword and Shield share the same fourth gym story milestone, but the editor labels it for the selected game. Sword projects show Bea 077. Shield projects show Allister 078.

When Royal Candy with Story Limits is already installed, KM Editor reads the installed cap ladder from the generated `exefs/main`. This keeps custom story cap values visible after apply instead of showing the default cap list again.

For executable story checks, KM Editor uses the `exefs/main` build ID to choose the Sword or Shield story progress accessors. If the executable belongs to the other game, staging is blocked instead of applying the wrong hook layout.

The story limit variant extends the base Royal Candy ExeFS signature rather than acting as an unrelated hook. That is why Royal Candy and Royal Candy with Story Limits are treated as the same feature family for overlap checks.

## Install Flow

The normal flow is:

1. Install [[Bag Hook]].
2. Open Royal Candy.
3. Choose Unlimited Royal Candy or Royal Candy with Story Limits.
4. Configure story cap values if using the story limit variant.
5. Stage the workflow.
6. Review the change plan.
7. Apply.

KM Editor writes only reviewed LayeredFS output. Base RomFS and ExeFS files are not edited directly.

## Save File Warning

Royal Candy uninstall is designed to remove only Royal Candy data where KM Editor can prove ownership. In theory that cleanup is safe, but it is highly recommended that players do not uninstall Royal Candy on a current save file that has already received, used, or depended on Royal Candy. Treat Royal Candy as install and keep for active playthroughs, and keep a save backup before removing it.

## Uninstall Flow

Use Remove Royal Candy to uninstall Royal Candy output safely.

Royal Candy uninstall:

- Clears only Bag Hook slot 1.
- Preserves Starting Items slots 2-20.
- Restores only `exefs/main` regions owned by Royal Candy from base.
- Preserves Catch Cap Editor and IV Screen if they are installed in the same generated `exefs/main`.
- Preserves Gym Uniform Removal's build-ID IPS32 patch.
- Restores only verified Royal Candy item text rows from base, preserving other layered text edits in the same files.
- Restores only the verified base Exp. Candy XL shop slot when cleaning the Dynite Ore Trader output, preserving unrelated shop edits in the same file.
- Preserves RomFS data files when KM Editor cannot prove exact Royal Candy data inside them.
- Deletes generated `exefs/main` only when no independent ExeFS hook remains.

If Bag Hook is uninstalled, Royal Candy is removed as a dependent workflow because Royal Candy requires Bag Hook slot 1.

Path names alone are not ownership. Royal Candy cleanup must not delete whole RomFS files such as `item.dat`, `item_hash_to_index.dat`, `shop_data.bin`, `data_table.gfpak`, or `placement.gfpak` merely because Royal Candy can use those paths. If safe row cleanup cannot be proven, KM Editor leaves the file in place and reports a warning instead of risking unrelated mod data.

## Conflict Rules

Royal Candy staging is blocked when:

- Bag Hook is missing.
- Bag Hook slot 1 is occupied by anything other than Royal Candy item `1128`.
- Royal Candy reserved ExeFS anchors are partially patched or do not match a known KM signature.
- Royal Candy item text and `exefs/main` identify different workflow variants.
- Royal Candy item text rows are only partially present or do not match the expected singular and plural names.
- Required source files cannot be decoded or resolved.
- The selected game/project paths fail validation.

If item text identifies Story Limits but `exefs/main` identifies Unlimited Royal Candy, or the reverse, KM Editor treats the output as mixed Royal Candy output. Remove or repair the stale output, then install one Royal Candy variant again.

The point is not to be fussy for sport. Royal Candy touches executable code, item data, text, and the shared Bag Hook route. The editor refuses ambiguous states so uninstall and reinstall remain predictable.
