# 60FPS Patch

60FPS Patch is a Tools workflow for Pokemon Sword and Pokemon Shield projects. It installs KM Editor's Sword and Shield 60 FPS timing patch into a LayeredFS output root.

This is not only an FPS unlock. The patch edits `exefs/main` and selected battle move-effect BSEQ files together so frame pacing, battle event timing, model animation timing, and move-effect timelines stay in the same neighborhood.

The base RomFS and ExeFS folders are not modified. KM Editor writes reviewed LayeredFS output after the patch is installed.

## Current Support

60FPS Patch supports the Sword and Shield 1.3.2 executables used by the current Sword and Shield ExeFS workflows.

| Game | Build ID | Notes |
| --- | --- | --- |
| Pokemon Sword 1.3.2 | `A3B75BCD3311385AEED67FBEEB79CBB7BF02F471` | Uses the Sword timing layout. |
| Pokemon Shield 1.3.2 | `A16802625E7826BF83B6F9708E475B912A9AB7DF` | Uses the Shield timing layout. |

If the selected project game does not match the detected executable build, staging is blocked instead of applying offsets for the wrong game.

## Install Flow

```mermaid
flowchart LR
    A["Open 60FPS Patch"] --> B["Check status"]
    B --> C["Install"]
    C --> D["Write exefs/main timing sites"]
    C --> E["Write move-effect BSEQ timing overlay"]
    D --> F["LayeredFS output"]
    E --> F
```

The tool reads the current output `exefs/main` when one exists, otherwise it starts from the clean base `exefs/main`. That lets 60FPS Patch install alongside other supported executable editors without throwing away their bytes.

## What It Writes

| Output | Purpose |
| --- | --- |
| `exefs/main` | Updates reserved `main.text` timing sites in the NSO. |
| `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` | Updates managed battle move-effect timelines. |
| `.km-editor/60fps-patch-manifest.json` | Records KM owned output for cleaner status and uninstall behavior. |

The managed BSEQ set is the move-effect sequence family with file names that start with `eg`, `es`, `et`, or `ew`. A complete supported Sword or Shield base RomFS has `1,010` managed files in that folder.

## Why ExeFS And RomFS Both Matter

Many 60 FPS patches change only the present interval or only the global frame pacing. That can make the game draw at 60 FPS, but battle timing still drifts because the battle scheduler, actor model animation speed, move effects, sounds, and hit events are not all controlled by one value.

KM Editor's patch treats the battle sequence as a timing package:

* The NVN present interval is changed to request 60 FPS presentation.
* The fixed frame duration sites are changed to 60 FPS timing.
* The battle event scheduler is pointed at the 1/60 timing value.
* Battle actor model speed is adjusted through the central actor timing path and direct actor speed seeds.
* Move-effect BSEQ frame fields are expanded so effect events no longer fire as if the old frame budget still applied.

That last part is the big difference from generic FPS patches. Move effects in Sword and Shield are data driven BSEQ files, so a present interval patch can still leave Ember, Tackle hits, Pokeball throws, cries, and stat-drop effects out of sync with the actor animation.

## ExeFS Patch Map

60FPS Patch owns these `main.text` timing families. The patcher verifies expected vanilla or KM owned bytes before writing.

| Surface | Sword offset | Shield offset | Purpose |
| --- | ---: | ---: | --- |
| NVN present interval | `0x018A2C88` | `0x018A2D18` | Requests present interval `1`. |
| Duration table index 0 | `0x000061F0` | `0x000061F0` | Changes one fixed duration source to the 60 FPS form. |
| Paired duration table index 0 | `0x0000620C` | `0x0000620C` | Changes the paired fixed duration source. |
| Inline frame duration low half | `0x005DE834` | `0x005DE834` | Updates the low half of an inline frame duration. |
| Inline frame duration high half | `0x005DE838` | `0x005DE838` | Updates the high half of an inline frame duration. |
| Battle event scheduler ADRP | `0x0131677C` | `0x013167AC` | Selects the 1/60 scheduler constant page. |
| Battle event scheduler LDR | `0x01316780` | `0x013167B0` | Loads the 1/60 scheduler constant. |
| Central actor model speed setter | `0x009D17B0` | `0x009D17B0` | Applies the model timing multiplier through the actor path. |
| Actor direct speed seed A | `0x009D05C8` | `0x009D05C8` | Changes a direct actor speed seed from `1.0` to `1.25`. |
| Actor direct speed seed B | `0x009D0834` | `0x009D0834` | Changes a direct actor speed seed from `0.5` to `0.625`. |
| Actor direct speed seed C | `0x009D0838` | `0x009D0838` | Changes a direct actor speed seed from `1.0` to `1.25`. |
| Actor direct speed seed D | `0x009D0848` | `0x009D0848` | Changes a direct actor speed seed from `0.5` to `0.625`. |

The actor timing values are intentionally not a simple half-speed patch. The shipped balance uses model speed `1.25` with the move-effect BSEQ frame fields scaled separately.

## BSEQ Timing Overlay

The RomFS side converts managed BSEQ files in:

```text
romfs/bin/battle/waza/sequence
```

For each managed file, KM Editor reads the `SESD` BSEQ layout and scales:

* The file `FrameCount`.
* Nonzero command `StartFrame` values.
* Nonzero command `EndFrame` values.

The current move-effect timeline scale is `2.25`. Values are rounded away from zero so the same clean base files generate the same output every time.

Move effects are stored per BSEQ file. The current tool applies one deterministic scale to the managed move-effect set, but the format means future targeted tuning can be done at individual move-effect file level when a specific move needs its own correction.

## How This Differs From Other 60 FPS Patches

Other Sword and Shield 60 FPS patches commonly focus on emulator-side timing, an IPS patch, or a small executable-only frame pacing edit. Those can be useful for testing, but they do not own the full battle timing package KM Editor is managing here.

KM Editor's 60FPS Patch is different in five practical ways:

1. It patches both `exefs/main` and move-effect BSEQ files.
2. It is build ID gated for Sword and Shield 1.3.2.
3. It uses the reserved region ledger so other KM executable editors know which bytes belong to 60FPS Patch.
4. It installs from the current generated `exefs/main` when present, so non-overlapping supported hooks survive.
5. It uninstalls only KM owned timing bytes and deterministic BSEQ output instead of deleting the whole generated `main` or sequence folder.

The tradeoff is that it should not be mixed casually with another FPS patch that edits the same timing sites. Pick one owner for the timing package.

## Black Battle Model Safety

Black model silhouettes in battle are usually a sign that the timing package is mixed or partial. The risky state is not "60 FPS" by itself. The risky state is actor animation timing, scheduler timing, move-effect timing, and loaded executable bytes disagreeing with each other.

To avoid that failure mode:

* Do not stack another 60 FPS, Dynamic FPS, or emulator IPS patch over this output.
* Do not copy an older `exefs/main` over the output after installing 60FPS Patch.
* Do not install only the ExeFS half or only the RomFS BSEQ half.
* Do not change the actor model timing in isolation. The model timing, battle scheduler, and BSEQ scale are paired.
* Do not replace the managed `eg`, `es`, `et`, or `ew` BSEQ files with another mod unless that mod's move timing should win.
* Do not try to repair black silhouettes by only halving or restoring model animation speed. That can make battle models, sounds, and move effects disagree even harder.

If black silhouettes appear, remove other FPS patches, restore or remove stale generated `exefs/main` and managed move-effect sequence output, then reinstall KM Editor's 60FPS Patch from a clean supported Sword or Shield 1.3.2 base.

## Compatibility

60FPS Patch is a Tool, but it follows the same ownership model as the hook aware Advanced Editors.

It can coexist with supported KM edits that own different regions, including [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Shiny Rate]], [[Type Chart]], [[Fashion Unlock]], [[Dynamax Adventures]], and [[Royal Candy]]. [[Gym Uniform Removal]] writes a separate build-ID IPS32 file, so it does not share the generated `exefs/main` bytes.

Other executable editors recognize installed or partial 60FPS Patch bytes as independent ExeFS state. Their uninstall and restore flows should preserve generated `exefs/main` when 60FPS Patch is still present.

[[Mod Merger]] does not merge ExeFS files, so it will not combine another mod's `exefs/main` with KM's 60FPS output. It does warn when selected RomFS files overlap the managed move-effect BSEQ set. If a merge overwrites those BSEQ files and KM's timing should win, reinstall 60FPS Patch after the merge.

## Uninstall

Uninstall restores only 60FPS Patch owned output:

* `exefs/main` timing sites are restored from the clean base executable.
* Generated move-effect BSEQ files are deleted only if their bytes still match KM's deterministic 60FPS output.
* Managed BSEQ files changed by another mod are left in place and reported instead of being deleted.
* Other supported executable edits are preserved in the generated `exefs/main`.

If every generated executable byte returns to the clean base executable, KM Editor removes the generated `exefs/main` so LayeredFS falls back to base.

## What It Does Not Change

60FPS Patch does not edit save data, `main.npdm`, `main.ro`, `main.data`, non-managed BSEQ files, Pokemon data, move data, trainer data, or raid data.

It also does not make every third party FPS patch compatible. If another mod owns the same executable timing sites or the same move-effect BSEQ files, one timing package has to win.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Sword or Shield 1.3.2 `exefs/main`.

If the game still runs at 30 FPS, make sure the output root contains the generated `exefs/main` and that the mod loader is loading that output.

If battle effects are early or late after merging other mods, reinstall 60FPS Patch so its managed BSEQ timing overlay is written last.

If black battle models appear, treat it as a mixed timing install first. Remove other FPS patches and stale generated timing output before testing unrelated graphics or model files.
