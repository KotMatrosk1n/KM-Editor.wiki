# 60FPS Patch

60FPS Patch is a Sword and Shield tool that installs the required executable timing core and lets you choose which verified battle, animation, camera, interface, demo, and recovery timing groups are synchronized for 60 frames per second.

## Before You Start

Provide clean Base RomFS and Base ExeFS paths, choose the matching Sword or Shield project, and validate a writable Output Root. The tool supports the verified Sword and Shield 1.3.2 executable builds; it blocks unknown or mixed builds.

| Game build | Executable build ID |
| --- | --- |
| Sword 1.3.2 | `A3B75BCD3311385AEED67FBEEB79CBB7BF02F471` |
| Shield 1.3.2 | `A16802625E7826BF83B6F9708E475B912A9AB7DF` |

If another mod changes battle sequences, camera files, or the same executable timing bytes, decide which output should win before installing.

## How To Use It

1. Open **Tools > 60FPS Patch**.
2. Review the detected status, managed file count, input problems, and conflicts for each timing group.
3. Set each group to **Synchronize for 60FPS** or **Remove KM timing**.
4. Choose **Apply configuration**.
5. Reopen or refresh the tool to confirm the installed status.

Use **Remove KM output** to restore the owned executable sites and remove every recognized KM-owned timing group. Changed or unowned files are preserved and reported.

## How The Patch Fits Together

The executable and RomFS sides solve different parts of the same timing problem:

```mermaid
flowchart LR
    A["Apply configuration"] --> B["Patch owned timing bytes in exefs/main"]
    A --> C["Write selected RomFS timing groups"]
    A --> G["Remove owned timing from deselected groups"]
    B --> D["Runtime advances at the new rate"]
    C --> E["Sequences, cameras, and animations use matching timing"]
    G --> H["Preserve changed or unowned files"]
    D --> F["Complete 60 FPS output"]
    E --> F
```

For example, a battle-camera file from another mod can coexist with the executable patch only when you deliberately choose which camera file wins. If the 60FPS version should win, complete the merge first and install this patch afterward.

## What It Writes

The patch combines two kinds of output:

- Targeted timing changes in `exefs/main`.
- Independently selectable managed RomFS groups for battle sequences, battle cameras, battle interface, battle models, opening and demos, and recovery animation.

The executable core is required while any 60FPS configuration is installed. The RomFS groups are independent choices, but a deselected group retains vanilla or external timing and may not match the new frame rate in that subsystem.

The managed RomFS set is format-aware rather than a folder-wide speed change:

| Data family | Managed location | Stored change |
| --- | --- | --- |
| Move-effect sequences | `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` plus the required `d230` and `ee*` set | Scales the file frame count and nonzero command start/end frames. |
| Battle cameras | `romfs/bin/battle/waza/camera/**/*.gfbcama` | Halves the stored clip frame rate while preserving keyframes. |
| Berry model clips | `romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm` and `ew752_kinomi.gfbanm` | Halves the stored clip frame rate. |
| Battle selectors | Supported `romfs/bin/appli/battle/bin/battle_*.arc` files | Doubles key-select BFLAN frame ranges and frame keys. |
| Demo sequences | Supported `romfs/bin/demo/sequence/*.bseq` files | Scales scripted demo timelines and absolute frame jump destinations, including evolution, post evolution, title and egg sequences. |
| Opening crowd | `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` | Expands `TranslateV0` flipbook data in the two managed animation clips and doubles their stored frame rate and keyframe span for 60 FPS sampling. |
| Recovery object | `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak` | Sets the three managed recovery clips to frame rate 24. |
| Ownership manifest | `.km-editor/60fps-patch-manifest.json` | Records the selected groups and recognized generated RomFS output for status, migration, and removal. |

## Stored Timing Rules

The general move-effect BSEQ scale is `2.25`. Ball, capture, Dynamax-transition, and supported demo timelines use `2.0`. BSEQ values are rounded away from zero, so the same clean input produces the same output every time.

A BSEQ conversion changes `FrameCount`, nonzero command `StartFrame` and `EndFrame` fields, and supported absolute frame jump destinations. Jump condition modes and unrelated payload fields remain unchanged. The camera and model passes change frame-rate fields without rebuilding their keyframes. Battle selector archives are narrower still: only members named `anim/*_key_select.bflan` are touched, and only their `pat1` range plus `FLPA`, `FLVC`, and `FLVI` frame keys are scaled.

The camera pass excludes `ballthrow`, `eg_ball`, `eg_hokaku`, `eg_land`, and `hokaku`. Opening and demos includes `sd9010_title.bseq`, `sd9110_evolution.bseq`, `sd9111_evolution_after.bseq` and the supported egg sequence. Absolute jump targets use the same scale as their timeline, preventing a jump from landing at an unscaled point after conversion.

The executable side owns verified presentation, fixed-duration, battle-scheduler, and actor-speed instruction sites. It requests the new present interval, points the battle scheduler at 1/60 timing, and pairs actor speed `1.25` with the data-side sequence scaling. It is not safe to copy only the executable or only the RomFS half into a mod pack.

## Output And Compatibility

Apply validates the complete selected configuration before writing. It installs the executable core, writes selected groups, removes recognized KM timing from deselected groups, updates ownership, and commits the whole reviewed operation together. A failed ordinary commit rolls back. An uncertain recovery state blocks another output operation until [[Output Safety And Recovery]] is resolved.

Remove KM output preflights the same executable restoration, managed file removals, legacy cleanup, ownership update, and mutation limit used by execution. It is available only when that complete operation is safe, including manifest-only cleanup after an external file is preserved.

For RomFS files, recognized ownership means the bytes match current deterministic output, an earlier recorded KM output, or an exact legacy output the tool knows how to clean up. A custom file at a managed path is preserved and reported as a conflict. The path alone is never enough to authorize deletion.

A conflict blocks Apply only while its group is selected. Deselecting that group preserves the external file and allows unrelated verified groups to proceed. A selected group with missing or invalid required Base RomFS input is blocked instead of being recorded as an enabled no-op.

[[Mod Merger]] ignores ExeFS but can replace a managed 60FPS RomFS file. If that happens, merge first and reinstall 60FPS Patch afterward when its timing should win.

## Upgrades And Shared Executable Edits

The tool recognizes supported older generated timing files for upgrade and restoration. Recognized obsolete output can be removed even when cleanup is the only required action. Custom files remain protected.

The executable ledger keeps FPS regions separate from [Trainer Whiteout](Trainer-Whiteout) and [Trainer Dynamax](Trainer-Dynamax). Applying or removing any one feature preserves the others.

Opening and demo synchronization does not guarantee perfect audio alignment in every cinematic. The starter presentation can still exhibit audio desynchronization; this release does not claim a correction for that scene.

## Common Problems Or Limits

- **Status is blocked:** the build is unsupported, an enabled group lacks verified input, or another mod changed an owned region.
- **Animations are still too fast or slow:** confirm the relevant timing group is selected and both ExeFS and its managed RomFS output are loading.
- **A particular battle or cinematic remains imperfect:** only the verified managed set is supported; unverified experiments are intentionally excluded.
- **Another mod owns a camera or sequence:** deselect that timing group to preserve the external file, or merge the outputs and apply KM timing last when KM should win.

Related: [[Mod Merger]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
