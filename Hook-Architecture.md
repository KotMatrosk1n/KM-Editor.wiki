# Hook Architecture

KM Editor's hook editors are built around one rule: every editor must know which bytes or slots it owns before it writes, updates, or uninstalls anything. This matters because the hook stack touches several high risk surfaces:

- `romfs/bin/script/amx/main_event_0020.amx`, the Bag event AMX script used for startup item grants.
- `romfs/bin/pml/item/item.dat`, the item table Royal Candy must extend for item id `1128`.
- `romfs/bin/pml/item/item_hash_to_index.dat`, the item hash lookup table Royal Candy must preserve exactly.
- `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq`, plus confirmed Dynamax `ee*.bseq` files, the BSEQ timing files managed by 60FPS Patch.
- `romfs/bin/battle/waza/camera/**/*.gfbcama`, the battle camera timing files managed by 60FPS Patch, except ball and capture camera folders.
- `romfs/bin/appli/battle/bin/battle_*.arc`, the battle UI archives where 60FPS Patch manages key select animation timing.
- `romfs/bin/demo/sequence/d010.bseq`, the opening demo BSEQ file managed by 60FPS Patch.
- `romfs/bin/battle/waza/sequence/d230.bseq`, the Dynamax demo BSEQ file managed by 60FPS Patch.
- `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak`, the opening stadium crowd animation archive managed by 60FPS Patch.
- `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak`, the Pokemon Center recovery archive managed by 60FPS Patch.
- `exefs/main`, the main executable NSO used by 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Royal Candy executable hooks, Shiny Rate, Type Chart, Fashion Unlock, Dynamax Adventures identity mirrors, Gym Uniform Removal validation, and Scarlet and Violet Hyperspace Bypass.
- `exefs/<build-id>.ips`, build-ID executable patches used by Gym Uniform Removal.

The hook editors are:

- [[Bag Hook]]: shared startup item grant hook and slot bank.
- [[60FPS Patch]]: independent frame pacing, battle scheduler, model animation, and move-effect timing patch.
- [[Catch Cap Editor]]: independent ExeFS hook for badge based catch caps.
- [[Hyper Training]]: independent ExeFS cutoff checks for the Battle Tower Hyper Training NPC.
- [[Gym Uniform Removal]]: independent build-ID IPS32 patch that keeps the player's current outfit during gym challenge and gym leader battle uniform-change calls.
- [[IV Screen]]: independent ExeFS hook for raw IV numbers on the Pokemon Summary stats graph.
- [[Shiny Rate]]: independent ExeFS edit for random shiny reroll odds.
- [[Type Chart]]: independent `main.ro` table edit for type-effectiveness values.
- [[Fashion Unlock]]: independent ExeFS getter stubs for fashion ownership checks.
- [[Dynamax Adventures]]: Max Lair table editor that writes `exefs/main` mirrors only for supported identity edits.
- [[Royal Candy]]: Bag Hook slot 1 plus Royal Candy RomFS and ExeFS edits.
- [[Starting Items]]: Bag Hook slots 2-20.
- [[Hyperspace Bypass]]: Scarlet and Violet ExeFS edit for the Hyperspace Hole and Hyperspace Fury user gate.

```mermaid
flowchart TB
    A["Hook Architecture"] --> B["Bag Hook"]
    A --> X["60FPS Patch"]
    A --> C["Catch Cap Editor"]
    A --> N["Hyper Training"]
    B --> D["Royal Candy"]
    B --> E["Starting Items"]
    X --> Y["60FPS exefs/main timing regions"]
    X --> Z["60FPS managed RomFS timing output"]
    D --> F["Bag Hook slot 1"]
    E --> G["Bag Hook slots 2-20"]
    A --> H["IV Screen"]
    A --> L["Gym Uniform Removal"]
    A --> V["Shiny Rate"]
    A --> P["Type Chart"]
    A --> R["Fashion Unlock"]
    A --> T["Dynamax Adventures"]
    A --> HB["Hyperspace Bypass"]
    C --> I["Catch Cap exefs/main regions"]
    N --> O["Hyper Training exefs/main regions"]
    H --> J["IV Screen exefs/main regions"]
    V --> W["Shiny Rate reroll loop control"]
    P --> Q["Type Chart main.ro table"]
    R --> S["Fashion ownership getter stubs"]
    T --> U["DA summary and validator mirrors"]
    HB --> HG["S/V Hyperspace gate instruction"]
    D --> K["Royal Candy RomFS and ExeFS ownership"]
    L --> M["Build-ID IPS32 patch"]
```

Catch Cap is independent of Bag Hook and Royal Candy. Current Catch Cap output patches both the trainer card display path and the runtime capture gate. Older display only output can be upgraded by staging and applying Catch Cap values again.

60FPS Patch is independent of Bag Hook and the Advanced Editors, but it still follows the hook ownership rules. It owns reserved `main.text` timing sites plus deterministic move-effect, Dynamax, battle camera, battle selector, demo, opening crowd, and Pokemon Center recovery RomFS timing output. Other ExeFS editors treat installed or partial 60FPS bytes as independent generated executable state, so their uninstall flows should preserve `exefs/main` when 60FPS Patch is still present.

Hyper Training is independent of Bag Hook, Catch Cap, IV Screen, and Royal Candy. It patches the Battle Tower Hyper Training NPC script, English dialogue, and a small set of reserved `exefs/main` cutoff checks. It does not own the broader visual tint paths for party or box sprites.

IV Screen is also independent of Bag Hook, Catch Cap, Hyper Training, and Royal Candy. It patches Pokemon Summary stat graph value sources and X toggle pane behavior in its own reserved `exefs/main` ranges.

Shiny Rate is independent of the other executable hook editors. It edits the shiny reroll compare and loop break branch in `main.text`, while Type Chart owns a `main.ro` table and 60FPS Patch plus the other executable hook editors own separate `main.text` ranges.

Type Chart is independent of the executable hook editors. It edits the raw type-effectiveness table in `main.ro`, while 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Shiny Rate, Fashion Unlock, and Royal Candy executable hooks own separate `main.text` ranges.

Fashion Unlock is independent of the other executable hook editors. It edits two small fashion ownership getter sites in `main.text`, while Type Chart owns a `main.ro` table and 60FPS Patch plus the other executable hook editors own separate `main.text` ranges.

Dynamax Adventures is conditional. Scalar Max Lair row edits write only the Adventure table, while species, form, and Gigantamax edits also write the hardcoded DA summary in `main.ro` plus validator mirror branches in `main.text`. Boss target stubs can be recognized and restored by the patcher, but boss editing is not exposed because live testing has not proven it safe.

Gym Uniform Removal is independent too, but it uses a build-ID IPS32 file instead of rewriting generated `exefs/main`. KM Editor still reads and validates `exefs/main` so it can choose the Sword or Shield handler offset safely. During apply, it regenerates `exefs/<build-id>.ips` so the uniform-change handler returns success while other generated main hooks remain untouched.

Hyperspace Bypass is separate from the Sword and Shield hook stack. It uses a Scarlet and Violet ExeFS ledger, supports the verified 4.0.0 Scarlet and Violet build IDs, and owns only the Hyperspace move user gate instruction. It writes standalone `exefs/main` output from its own editor panel and does not use Trinity Mod Manager output.

## Why The Architecture Exists

Older patches often assume they are the only patch touching a file. That is fragile once multiple mods share `exefs/main` or the same startup script. KM Editor avoids that by separating identity, ownership, and payload:

- Identity tells KM Editor whether a known hook is installed.
- Ownership tells KM Editor which bytes or slots belong to which feature.
- Payload tells KM Editor which small part of that owned region can change, such as a Catch Cap table byte or a Bag Hook slot item id.

This lets one editor uninstall itself without deleting another editor's output from the same file.

## File Ownership Model

### Bag Event AMX

Bag Hook owns the shared grant route in:

`romfs/bin/script/amx/main_event_0020.amx`

Bag Hook installs the shared V2 slot bank. Starting Items and Royal Candy do not install their own separate startup hooks. They claim payload inside Bag Hook's slot bank:

- Slot 1: Royal Candy only.
- Slots 2-20: Starting Items only.

The executable Bag Hook procedure contains only executable AMX cells: the procedure header, 20 slot records, and the return trailer. Bag Hook's V2 identity marker is stored in AMX data, not in the code section, so the script VM never interprets marker bytes as instructions.

If Bag Hook is uninstalled, KM Editor removes the Bag Hook output and clears the dependent slot bank. It may also restore verified ExeFS bytes owned by Royal Candy because Royal Candy depends on Bag Hook slot 1. It does not delete unrelated RomFS files merely because they live at paths Royal Candy can use.

### RomFS item tables

Royal Candy owns item data output for item id `1128` in:

`romfs/bin/pml/item/item.dat`

Royal Candy uses Rare Candy item id `50` as the template, but the final output is not a simple in place clone. The writer:

- Shapes the existing item `1128` raw row when that row is not shared.
- Appends a unique 0x30-byte Royal Candy raw item row.
- Increments the raw row count in `item.dat`.
- Redirects item id `1128` to the appended row through the item index table.
- Sets Royal Candy's row as a key item style Rare Candy derivative: price `1`, watts `0`, key item pouch, item type `9`, Pokemon targetable use behavior, level up behavior, and Rare Candy sprite, sort, and use metadata.

The appended raw row and the item id `1128` index redirect are generated output owned by Royal Candy. They are treated as part of the Royal Candy feature family, not as shared Bag Hook payload.

Royal Candy also resolves:

`romfs/bin/pml/item/item_hash_to_index.dat`

That file is a preservation surface, not an allocation surface. KM Editor must not parse, filter, normalize, or shrink it while installing Royal Candy. If older generated output contains a filtered hash table and the clean base table is available, Royal Candy repair or apply restores the full base hash table bytes. A lone hash table override is not treated as a Royal Candy install signature by itself.

Ownership is more specific than a file path. A LayeredFS file at a path Royal Candy can use may also contain user edits from another editor. Cleanup therefore needs a proven Royal Candy marker, row, slot, or byte range before changing the file. When the current cleanup code cannot isolate exact Royal Candy data, it preserves the file instead of deleting it.

### ExeFS main

For Sword and Shield, 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Shiny Rate, Type Chart, Fashion Unlock, Dynamax Adventures, and Royal Candy share the same file path:

`exefs/main`

They do not share byte ranges. The reserved region ledger records each known owner and range. Uninstall flows restore only the regions for that owner from the clean base executable, then decide whether the generated `exefs/main` should remain:

- If another independent ExeFS hook is still installed, keep the generated `exefs/main`.
- If no independent ExeFS hook remains and the restored file matches base behavior, delete the generated `exefs/main` so LayeredFS falls back to base.

For Scarlet and Violet, Hyperspace Bypass also writes `exefs/main`, but it is tracked by a separate Scarlet and Violet ledger. Sword and Shield ownership rules do not cross into Scarlet and Violet projects, and Scarlet and Violet ownership rules do not cross into Sword and Shield projects.

## Reserved Region Ledger

The ledger is the internal map KM Editor uses to prevent accidental overlap. It distinguishes:

- `owns-file`: Bag Hook owns the generated AMX hook file.
- `payload-only`: another editor may change payload inside a known owned structure.
- `owns-record`: an editor owns a generated table record, pointer, or slot rather than a fixed executable byte range.
- `preserve-exact`: an editor may require a file for validation or repair, but must preserve its bytes unless it is restoring known-bad generated output back to base.
- `do-not-overwrite`: the region identifies or controls a hook and must not be overwritten by other editors.
- `do-not-allocate`: the region is reserved as code cave space and must not be used by another hook allocator.

Important RomFS ownership:

| Owner | Path | Ownership | Rule |
| --- | --- | --- | --- |
| Bag Hook | `romfs/bin/script/amx/main_event_0020.amx` | Shared hook file and V2 marker | Owns the grant route and slot bank. |
| Royal Candy | `romfs/bin/pml/item/item.dat` | Item id `1128` index redirect plus appended 0x30-byte Royal Candy raw row | Must append/redirect the row instead of only overwriting the existing target row. |
| Royal Candy | `romfs/bin/pml/item/item_hash_to_index.dat` | Preservation/repair surface | Preserve exact source bytes; restore full base bytes if old KM output filtered the table. |
| 60FPS Patch | `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` plus confirmed Dynamax `ee*.bseq` files | Generated battle timing output | Owns only deterministic 60FPS output whose bytes still match KM's generated BSEQ conversion. |
| 60FPS Patch | `romfs/bin/battle/waza/camera/**/*.gfbcama` | Generated battle camera timing output | Owns only deterministic 60FPS output whose bytes still match KM's generated GF camera conversion. Ball and capture camera folders are excluded from the active camera pass. |
| 60FPS Patch | `romfs/bin/appli/battle/bin/battle_*.arc` | Generated battle selector timing output | Owns only deterministic 60FPS output for supported archives containing key select BFLAN animations. |
| 60FPS Patch | `romfs/bin/demo/sequence/d010.bseq`, `romfs/bin/battle/waza/sequence/d230.bseq` | Generated demo timing output | Owns only deterministic 60FPS output whose bytes still match KM's generated BSEQ conversion. |
| 60FPS Patch | `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` | Generated opening crowd animation output | Owns only deterministic 60FPS output whose bytes still match KM's generated archive conversion. |
| 60FPS Patch | `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak` | Generated Pokemon Center recovery timing output | Owns only deterministic 60FPS output whose bytes still match KM's generated archive conversion. |

Important `exefs/main` families:

| Owner | Purpose | Region family |
| --- | --- | --- |
| 60FPS Patch | Frame pacing, fixed duration sources, battle event scheduler timing, actor model timing, and direct actor speed seeds | `main.text+0x0000....`, `0x005D....`, `0x009D....`, `0x0131....`, `0x018A....` |
| Catch Cap | Badge catch cap display hook, runtime capture gate, table, marker, return path, and fixed caves | `main.text+0x013A....` |
| Hyper Training | Battle Tower NPC picker cutoff compares and branches | `main.text+0x00F9....` |
| IV Screen | Pokemon Summary stat text and graph value wrappers, X toggle refresh, EV overlay suppression, marker, and fixed caves | `main.text+0x0138....`, `0x0139....` |
| Shiny Rate | Random shiny reroll compare and loop break branch | `main.text+0x00D31488`, `main.text+0x00D314B8` |
| Type Chart | Type-effectiveness table | `main.ro+0x00743600..0x00743743` |
| Fashion Unlock | Fashion ownership getter stubs | `main.text+0x0143....` |
| Dynamax Adventures | Hardcoded Max Lair summary and validator mirror branches for supported identity edits | `main.ro+0x00774054`, `main.text+0x00EA....` |
| Royal Candy | Item route, EXP candy route, quantity, bag UI, use/decrement behavior, consumable route, and virtual inventory helpers | `main.text+0x0074....`, `0x0075....`, `0x007B....`, `0x007D....`, `0x0142....` |
| Royal Candy with Story Limits | Story cap gates and quantity clamp branches | additional `0x007B....` anchors |
| Hyperspace Bypass | Scarlet and Violet Hyperspace move user gate | `main.text+0x02873A50` |

Royal Candy and Royal Candy with Story Limits are treated as the same feature family because the story limit variant extends the base Royal Candy behavior. Catch Cap Editor is a separate feature family and must not overlap Royal Candy ranges.

Gym Uniform Removal validates an `exefs/main` handler range but writes its patch as `exefs/<build-id>.ips`. Its reserved handler range is still tracked so KM can block mixed-game projects and unknown handler bytes before generating the IPS file.

The Royal Candy startup grant repair corrected Royal Candy's RomFS item data ownership and hash table preservation so Bag Hook can grant item `1128` and the game can resolve it correctly. The current Royal Candy behavior also reserves virtual ownership and virtual count helper ranges so the bag can show the normal multi use prompt while Royal Candy is active.

## Dependency Rules

| Editor | Requires Bag Hook | Uses AMX | Uses ExeFS | Independent of Royal Candy |
| --- | --- | --- | --- | --- |
| Bag Hook | No | Yes | No | Yes |
| 60FPS Patch | No | No | Yes | Yes |
| Catch Cap Editor | No | No | Yes | Yes |
| Hyper Training | No | Hyper Training script | Yes | Yes |
| Gym Uniform Removal | No | No | IPS32 | Yes |
| IV Screen | No | No | Yes | Yes |
| Shiny Rate | No | No | Yes | Yes |
| Type Chart | No | No | Yes | Yes |
| Fashion Unlock | No | No | Yes | Yes |
| Dynamax Adventures | No | No | Conditional for identity edits | Yes |
| Hyperspace Bypass | No | No | Yes | Yes |
| Royal Candy | Yes | Slot 1 | Yes | No, it is its own Royal Candy family |
| Starting Items | Yes | Slots 2-20 | No | Yes |

If Royal Candy or Starting Items are staged without Bag Hook installed, KM Editor blocks staging and explains that Bag Hook must be installed first. Catch Cap Editor and Hyper Training do not need Bag Hook.

Catch Cap and Hyper Training are safe to install, update, and restore throughout the game because they do not grant inventory, touch save data, or depend on startup state. Bag Hook and the workflows that depend on it are different. Royal Candy and Starting Items are best installed at the beginning of a playthrough, ideally on a fresh or early save, and then kept for that save.

If Bag Hook is installed with an older code section marker layout, KM Editor treats it as repairable. Bag Hook repair, Royal Candy apply, or Starting Items apply migrates the marker into AMX data before any slot payload is written.

## Safe Uninstall Principles

Uninstall is intentionally specific:

- 60FPS Patch uninstall restores only 60FPS owned `main.text` timing sites and deletes only generated managed RomFS timing files that still match KM-owned output, preserving other executable edits and user or modded RomFS files.
- Bag Hook uninstall removes Bag Hook and dependent Royal Candy/Starting Items output, but preserves independent Catch Cap Editor and Hyper Training ExeFS when present.
- Bag Hook uninstall does not delete RomFS files such as item, shop, raid/encounter, or placement data by path just because Royal Candy can use them.
- Royal Candy uninstall clears only Bag Hook slot 1, restores only ExeFS regions owned by Royal Candy, and restores only verified Royal Candy item text rows, preserving Starting Items, 60FPS Patch, Catch Cap Editor output, Hyper Training output, Shiny Rate output, and unrelated RomFS edits.
- Catch Cap Editor uninstall restores only ExeFS regions owned by Catch Cap, preserving 60FPS Patch, Hyper Training, IV Screen, Shiny Rate, Fashion Unlock, Royal Candy, Bag Hook, and Starting Items.
- Hyper Training restore writes only Hyper Training-owned script/runtime cutoff checks, preserving 60FPS Patch, Catch Cap Editor, IV Screen, Shiny Rate, Fashion Unlock, Royal Candy, Bag Hook, and Starting Items.
- Shiny Rate restore writes only Shiny Rate-owned reroll loop bytes, preserving 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Type Chart, Fashion Unlock, Royal Candy, Bag Hook, and Starting Items.
- Type Chart restore writes only Type Chart-owned `main.ro` table bytes, preserving 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Shiny Rate, Fashion Unlock, Royal Candy, Bag Hook, and Starting Items.
- Fashion Unlock uninstall restores only Fashion Unlock-owned getter bytes, preserving 60FPS Patch, Catch Cap Editor, Hyper Training, IV Screen, Shiny Rate, Royal Candy, Type Chart, Bag Hook, and Starting Items.
- Dynamax Adventures restore removes only DA owned table output, hardcoded summary bytes, validator mirror NOPs, and recognized boss target stubs, preserving other generated executable edits.
- Hyperspace Bypass uninstall restores only its Scarlet and Violet Hyperspace gate instruction from base `exefs/main`, preserving other generated executable edits.
- Gym Uniform Removal uninstall removes only its build-ID IPS file, preserving generated `exefs/main` output from other hook editors.
- IV Screen uninstall restores only ExeFS regions owned by IV Screen, preserving 60FPS Patch, Catch Cap Editor, Hyper Training, Shiny Rate, Fashion Unlock, Gym Uniform Removal, Royal Candy, Bag Hook, and Starting Items.
- Starting Items are removed by clearing selected slots 2-20 and applying the slot update; slot 1 is never touched by Starting Items.

The result is less exciting than a blind delete, which is precisely the point.
