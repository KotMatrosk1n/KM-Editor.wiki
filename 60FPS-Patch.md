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

For example, two conflicting battle camera assets require a complete file choice. Select the asset that belongs with the intended timing configuration; choosing unrelated bytes from each would not establish a coherent camera timeline.

## What It Writes

The patch combines two kinds of output:

- Targeted timing changes in `exefs/main`.
- Independently selectable managed RomFS groups for battle sequences, battle cameras, battle interface, battle models, opening and demos, and recovery animation.

The executable core is required while any 60FPS configuration is installed. The RomFS groups are independent choices, but a deselected group retains vanilla or external timing and may not match the new frame rate in that subsystem.

The managed RomFS set is format-aware rather than a folder-wide speed change:

| Data family | Managed location | Stored change |
| --- | --- | --- |
| Move-effect sequences | `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` plus the required `d230` and `ee*` set | Scales the file frame count and nonzero command start/end frames. |
| Battle cameras | `romfs/bin/battle/waza/camera/**/*.gfbcama` | Preserves original elapsed time data and restores recognized older half speed conversions. |
| Berry model clips | `romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm` and `ew752_kinomi.gfbanm` | Preserves original clip timing and restores recognized older conversions. |
| Battle selectors | Supported `romfs/bin/appli/battle/bin/battle_*.arc` files | Preserves original animation timing while the runtime handles selection timing; recognized older scaled archives can be restored. |
| Demo sequences | Supported `romfs/bin/demo/sequence/*.bseq` files | Scales scripted demo timelines and absolute frame jump destinations, including evolution, post evolution, title and egg sequences. |
| Opening crowd | `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` | Expands `TranslateV0` flipbook data in the two managed animation clips and doubles their stored frame rate and keyframe span for 60 FPS sampling. |
| Recovery object | `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak` | Preserves original animation data with the current runtime timing and restores recognized older conversions. |
| Ownership manifest | `.km-editor/60fps-patch-manifest.json` | Records the selected groups and recognized generated RomFS output for status, migration, and removal. |

## Stored Timing Rules

The **Battle models** group also corrects six stadium screen animations in each of thirteen existing stadium archives per edition. Atlas tile changes repeat their original display samples, while continuous scrolling interpolates between samples. Unrelated archive members and the existing crowd conversion are preserved.

The executable core extends the Gigantamax appearance cleanup watchdog to 960 callbacks at 60 FPS so the supported animation and effect cleanup can finish. Removing an individual animation component keeps this core correction; removing the complete patch restores the original instruction. Reapply **Apply configuration** after updating KM Editor to receive the new timing in existing output.

Supported field crowd animations also receive their required timing correction, covering 24 clips in 14 archives per edition while retaining the separate opening conversion. The writer preserves other archive members and does not treat a shared demo archive as permission to rewrite its unrelated content.

Complete FPS configurations can exceed 2,048 output files. The reviewed FPS transaction and History support the complete set under a bounded 4,096 file ceiling. This does not raise Mod Merger's separate 2,048 file limit or remove source, ownership, and stale review checks.

Managed move effect, ball, capture, Dynamax transition and supported demo BSEQ timelines use `2.0`. BSEQ values are rounded away from zero, so the same clean input produces the same output every time.

A BSEQ conversion changes `FrameCount`, nonzero command `StartFrame` and `EndFrame` fields, supported multi hit ranges and absolute frame jump destinations. Jump condition modes and unrelated payload fields remain unchanged. Current camera, berry model, battle selector and recovery asset handling retains original elapsed time data. Migration recognizes earlier frame rate or keyframe conversions so their owned timing can be restored without assuming every custom file belongs to KM.

Camera conversion distinguishes verified frame based clips from elapsed time assets. Recognized older conversions can be restored when the current timing model requires original elapsed time data. Opening and demos includes `sd9010_title.bseq`, `sd9110_evolution.bseq`, `sd9111_evolution_after.bseq` and the supported egg sequence. Absolute jump targets use the same scale as their timeline, preventing a jump from landing at an unscaled point after conversion.

The executable side owns verified presentation, battle scheduling, attack windup, message waits and input repeat timing. It requests the new present interval and coordinates elapsed time with the data side. Earlier actor speed compensation is not the current timing model. It is not safe to copy only the executable or only the RomFS half into a mod pack.

## Coordinated Timing

The managed configuration also coordinates supported field cameras and shake, fades, script waits, movement and scoped AI timers. Automatic battle message waits, letter reveal, embedded pauses and menu repeat delays retain their intended duration while immediate input can still register each rendered frame. Attack windup follows the supported motion timing.

Sequence conversion also handles supported multi hit ranges and absolute frame destinations. Seconds based fields and unrecognized command payloads are not multiplied merely because they occur in the same file. Selected groups and exact source layouts determine which fields are owned.

## Input During List Scrolling

The executable timing core consumes each accepted press or repeat once and retains queued direction changes until list scrolling can process them. The queue holds up to sixteen inputs while preserving the original bounds, wrapping and perpendicular input behavior; it clears when the list becomes inactive.

After updating KM Editor, reapply **Apply configuration** to existing 60FPS output to receive this correction. Updating the desktop app alone does not rewrite a previously generated `exefs/main`. The normal upgrade and restoration checks preserve unrelated executable features. Verify rapid controller D-pad taps through both upward and downward scroll transitions in your game setup.

## Output And Compatibility

Apply validates the complete selected configuration before writing. It installs the executable core, writes selected groups, removes recognized KM timing from deselected groups, updates ownership, and commits the whole reviewed operation together. A failed ordinary commit rolls back. An uncertain recovery state blocks another output operation until [[Output Safety And Recovery]] is resolved.

Remove KM output preflights the same executable restoration, managed file removals, legacy cleanup, ownership update, and mutation limit used by execution. It is available only when that complete operation is safe, including manifest-only cleanup after an external file is preserved.

For RomFS files, recognized ownership means the bytes match current deterministic output, an earlier recorded KM output, or an exact legacy output the tool knows how to clean up. A custom file at a managed path is preserved and reported as a conflict. The path alone is never enough to authorize deletion.

A conflict blocks Apply only while its group is selected. Deselecting that group preserves the external file and allows unrelated verified groups to proceed. A selected group with missing or invalid required Base RomFS input is blocked instead of being recorded as an enabled no-op.

[Mod Merger](Mod-Merger) supports executable patches and compatible Advanced executable image comparison as well as RomFS data. Review the selected timing configuration and complete conflicting assets coherently; a field merge is not proof of runtime timing compatibility.

## Upgrades And Shared Executable Edits

The tool recognizes supported older generated timing files for upgrade and restoration. Recognized obsolete output can be removed even when cleanup is the only required action. Custom files remain protected.

A complete verified FPS update pasted over existing output can be removed and reapplied even if its bytes differ from an older ownership fingerprint. The tool verifies the actual current files before adopting the supported update. A path match alone is insufficient, and unrelated ownership, runtime mutable files, or files changed after Review remain protected.

The executable ledger keeps FPS regions separate from [Trainer Whiteout](Trainer-Whiteout) and [Trainer Dynamax](Trainer-Dynamax). Applying or removing any one feature preserves the others.

Opening and demo synchronization does not guarantee perfect audio alignment in every cinematic. The starter presentation can still exhibit audio desynchronization; this release does not claim a correction for that scene.

## Common Problems Or Limits

- **Status is blocked:** the build is unsupported, an enabled group lacks verified input, or another mod changed an owned region.
- **Animations are still too fast or slow:** confirm the relevant timing group is selected and both ExeFS and its managed RomFS output are loading.
- **A particular battle or cinematic remains imperfect:** only the verified managed set is supported; unverified experiments are intentionally excluded.
- **Another mod owns a camera or sequence:** deselect that timing group to preserve the external file, or merge the outputs and apply KM timing last when KM should win.

Related: [[Mod Merger]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]

## Cheering Outcomes And Shared Scripts

[Fairy Gym Boosts](Fairy-Gym-Boosts) and [Marnie Wyndon Boosts](Marnie-Wyndon-Boosts) own answer outcomes separately from timing. Applying either editor preserves installed timing. Installing, upgrading or removing the supported 60FPS output preserves those custom outcomes. A historical whole file hash does not authorize deleting unrelated outcome edits. Compatible shared script edits, including Raid Dens, are preserved; unsupported custom timing remains protected and can require a conflict choice.
