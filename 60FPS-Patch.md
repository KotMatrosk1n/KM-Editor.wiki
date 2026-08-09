# 60FPS Patch

60FPS Patch is a Sword and Shield tool that updates supported battle, animation, camera, interface, demo, and field timing so the game can run correctly at 60 frames per second.

## Before You Start

Provide clean Base RomFS and Base ExeFS paths, choose the matching Sword or Shield project, and validate a writable Output Root. The tool supports the verified Sword and Shield 1.3.2 executable builds; it blocks unknown or mixed builds.

| Game build | Executable build ID |
| --- | --- |
| Sword 1.3.2 | `A3B75BCD3311385AEED67FBEEB79CBB7BF02F471` |
| Shield 1.3.2 | `A16802625E7826BF83B6F9708E475B912A9AB7DF` |

If another mod changes battle sequences, camera files, or the same executable timing bytes, decide which output should win before installing.

## How To Use It

1. Open **Tools > 60FPS Patch**.
2. Review the detected status, managed file count, and conflicts.
3. Choose **Install**.
4. Reopen or refresh the tool to confirm the installed status.

Use **Uninstall** to remove only KM-owned 60FPS output.

## How The Patch Fits Together

The executable and RomFS sides solve different parts of the same timing problem:

```mermaid
flowchart LR
    A["Install 60FPS Patch"] --> B["Patch owned timing bytes in exefs/main"]
    A --> C["Write the managed RomFS timing set"]
    B --> D["Runtime advances at the new rate"]
    C --> E["Sequences, cameras, and animations use matching timing"]
    D --> F["Complete 60 FPS output"]
    E --> F
```

For example, a battle-camera file from another mod can coexist with the executable patch only when you deliberately choose which camera file wins. If the 60FPS version should win, complete the merge first and install this patch afterward.

## What It Writes

The patch combines two kinds of output:

- Targeted timing changes in `exefs/main`.
- Managed RomFS overlays for supported battle sequences, cameras, interface animations, opening/demo timing, selected object animations, and recovery animation data.

Both parts matter. Installing only one can produce animation, camera, or interface timing that no longer matches the new frame rate.

The managed RomFS set is format-aware rather than a folder-wide speed change:

| Data family | Managed location | Stored change |
| --- | --- | --- |
| Move-effect sequences | `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` plus the required `d230` and `ee*` set | Scales the file frame count and nonzero command start/end frames. |
| Battle cameras | `romfs/bin/battle/waza/camera/**/*.gfbcama` | Halves the stored clip frame rate while preserving keyframes. |
| Berry model clips | `romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm` and `ew752_kinomi.gfbanm` | Halves the stored clip frame rate. |
| Battle selectors | Supported `romfs/bin/appli/battle/bin/battle_*.arc` files | Doubles key-select BFLAN frame ranges and frame keys. |
| Demo sequences | Supported `romfs/bin/demo/sequence/*.bseq` files | Scales scripted demo timelines and applies the opening sequence correction. |
| Opening crowd | `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` | Expands `TranslateV0` flipbook data in the two managed animation clips and doubles their stored frame rate and keyframe span for 60 FPS sampling. |
| Recovery object | `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak` | Sets the three managed recovery clips to frame rate 24. |
| Ownership manifest | `.km-editor/60fps-patch-manifest.json` | Records recognized generated RomFS output for status and uninstall. |

## Stored Timing Rules

The general move-effect BSEQ scale is `2.25`. Ball, capture, Dynamax-transition, and supported demo timelines use `2.0`. BSEQ values are rounded away from zero, so the same clean input produces the same output every time.

A BSEQ conversion changes only `FrameCount` plus nonzero command `StartFrame` and `EndFrame` fields. The camera and model passes change frame-rate fields without rebuilding their keyframes. Battle selector archives are narrower still: only members named `anim/*_key_select.bflan` are touched, and only their `pat1` range plus `FLPA`, `FLVC`, and `FLVI` frame keys are scaled.

The camera pass excludes `ballthrow`, `eg_ball`, `eg_hokaku`, `eg_land`, and `hokaku`. The demo pass excludes `sd9010_title.bseq`, `sd9110_evolution.bseq`, and `sd9111_evolution_after.bseq`. Those exclusions prevent a broad timing conversion from claiming sequences with different completion or capture behavior.

The executable side owns verified presentation, fixed-duration, battle-scheduler, and actor-speed instruction sites. It requests the new present interval, points the battle scheduler at 1/60 timing, and pairs actor speed `1.25` with the data-side sequence scaling. It is not safe to copy only the executable or only the RomFS half into a mod pack.

## Output And Compatibility

The installer validates owned bytes and managed files before writing. Uninstall restores only the feature's executable bytes and removes only its recognized RomFS overlays. Other supported ExeFS features remain intact.

For RomFS files, recognized ownership means the bytes match current deterministic output, an earlier recorded KM output, or an exact legacy output the tool knows how to clean up. A custom file at a managed path is preserved and reported as a conflict. The path alone is never enough to authorize deletion.

[[Mod Merger]] ignores ExeFS but can replace a managed 60FPS RomFS file. If that happens, merge first and reinstall 60FPS Patch afterward when its timing should win.

## Common Problems Or Limits

- **Status is blocked:** the build is unsupported or another mod changed an owned region.
- **Animations are still too fast or slow:** confirm both ExeFS and managed RomFS output are loading.
- **A particular battle or cinematic remains imperfect:** only the verified managed set is supported; unverified experiments are intentionally excluded.
- **Another mod's camera or sequence disappeared:** the two outputs overlap and need an explicit merge order.

Related: [[Mod Merger]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
