# 60FPS Patch

60FPS Patch is a Tools workflow for Pokemon Sword and Pokemon Shield projects. It installs KM Editor's Sword and Shield 60 FPS timing package into a LayeredFS output root.

This is not only an FPS unlock. The patch edits `exefs/main`, battle move effect BSEQ files, item effect timing, Dynamax timing sequences, battle camera animation files, battle menu selector animations, supported demo sequence files, the opening stadium crowd archive, berry model animation timing, and the Pokemon Center recovery archive as one timing package. The goal is to make the game render at 60 FPS without making battle effects, throws, cries, hit events, text boxes, camera movement, selector movement, demo cues, and model motion drift apart.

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
    C --> E["Write battle BSEQ timing output"]
    C --> K["Write battle camera timing output"]
    C --> L["Write battle selector timing output"]
    C --> G["Write supported demo BSEQ timing output"]
    C --> H["Write opening crowd archive"]
    C --> I["Write Pokemon Center recovery archive"]
    C --> J["Remove exact legacy 1.6.0 trainer ball output"]
    D --> F["LayeredFS output"]
    E --> F
    K --> F
    L --> F
    G --> F
    H --> F
    I --> F
    J --> F
```

The tool reads the current output `exefs/main` when one exists, otherwise it starts from the clean base `exefs/main`. That lets 60FPS Patch install alongside other supported executable editors without throwing away their bytes.

## What It Writes

| Output | Purpose |
| --- | --- |
| `exefs/main` | Updates reserved `main.text` timing sites in the NSO. |
| `romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq` | Updates the managed battle move effect timelines. A complete supported base has `1,010` files in this prefix set. |
| `romfs/bin/battle/waza/sequence/d230.bseq` and required `ee*.bseq` files | Updates confirmed Dynamax, ball, capture, and special battle timing sequences outside the prefix set. |
| `romfs/bin/battle/waza/camera/**/*.gfbcama` | Slows managed battle camera clips by changing their GF animation frame rate. Ball and capture camera folders are intentionally excluded. |
| `romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm` and `romfs/bin/battle/waza/model/anm/ew752_kinomi.gfbanm` | Slows confirmed berry model animation clips while leaving keyframes intact. |
| `romfs/bin/appli/battle/bin/battle_*.arc` | Updates battle menu key select BFLAN timelines inside supported battle UI archives. |
| `romfs/bin/demo/sequence/*.bseq` | Updates supported demo sequence BSEQ files found in the selected Base RomFS. `d010.bseq` has an additional opening crowd startup fix. `sd9010_title.bseq`, `sd9110_evolution.bseq`, and `sd9111_evolution_after.bseq` are intentionally excluded. |
| `romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` | Updates the opening stadium crowd material flipbook so it samples cleanly at 60 FPS. |
| `romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak` | Slows the Pokemon Center recovery object animation clips so the heal animation stays aligned. |
| `.km-editor/60fps-patch-manifest.json` | Records KM owned output for cleaner status and uninstall behavior. |

The fixed battle BSEQ set is:

```text
d230
ee101 ee102 ee103 ee104 ee105 ee106 ee107 ee108 ee109 ee110 ee111 ee112 ee113
ee311 ee312 ee315 ee316 ee326 ee327 ee328 ee330 ee331 ee332 ee333
ee340 ee341 ee343 ee344 ee347 ee349 ee350 ee351 ee354
ee400 ee401 ee402 ee403 ee404 ee405 ee406 ee407 ee408 ee409 ee411 ee412 ee420
ee502 ee630
```

Confirmed item effect timing files are also managed when present:

```text
ee004 ee004_g ee005 ee005_g ee006 ee006_g
```

The `eg_ball01`, `eg_ball01_crw`, `eg_ball02`, `eg_ball02_crw`, `eg_ball03`, and `eg_ball03_crw` files live inside the normal `eg` prefix set, but they use the ball timing scale instead of the general move effect scale.

The total RomFS count depends on how many supported demo BSEQ files, battle camera files, model animation files, and battle UI archives exist in the selected Base RomFS. The current complete Sword and Shield 1.3.2 base set used by KM Editor has `43` managed demo BSEQ files after excluding the title and evolution sequences, `394` managed battle camera files, `2` managed berry model animation files, and `42` managed battle UI archives, so a full install shows `1,548` managed RomFS files.

## Why ExeFS And RomFS Both Matter

Many 60 FPS patches change only the present interval or only the global frame pacing. That can make the game draw at 60 FPS, but battle timing still drifts because the battle scheduler, actor model animation speed, move effects, sounds, and hit events are not all controlled by one value.

KM Editor's patch treats the battle sequence as a timing package:

* The NVN present interval is changed to request 60 FPS presentation.
* The fixed frame duration sites are changed to 60 FPS timing.
* The battle event scheduler is pointed at the 1/60 timing value.
* Battle actor model speed is adjusted through the central actor timing path and direct actor speed seeds.
* Move effect BSEQ frame fields are expanded so effect events no longer fire as if the old frame budget still applied.
* Confirmed Dynamax, ball, capture, and special battle BSEQ files use their own timing split so the ball, effects, Pokemon, audio, and UI updates land together.
* Managed battle camera clips have their GF animation frame rate halved so camera pans and cuts do not run at double speed.
* Battle menu key select animations have their BFLAN frame ranges and frame keys stretched so selector movement does not feel accelerated at 60 FPS.
* Supported demo BSEQ files are scaled so cinematic cues, sound, object motion, and text events do not run at double speed.
* The opening stadium crowd material animation is converted from a 30 FPS flipbook to a 60 FPS flipbook so the audience does not flicker in cinematics.
* Confirmed berry model animation clips are slowed so berry related item effects stay aligned.
* Pokemon Center recovery object clips are slowed to keep the healing machine animation from finishing early.

That last group is the big difference from generic FPS patches. Move effects and demos in Sword and Shield are data driven BSEQ files, so a present interval patch can still leave Ember, Tackle hits, Pokeball throws, cries, stat drops, stadium crowds, and scripted demo cues out of sync.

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

The actor timing values are intentionally not a simple half speed patch. The shipped balance uses model speed `1.25` with BSEQ frame fields scaled separately.

## BSEQ Timing Overlay

The RomFS side converts managed battle sequence files in:

```text
romfs/bin/battle/waza/sequence
```

For each managed BSEQ file, KM Editor reads the `SESD` layout and scales:

* The file `FrameCount`.
* Nonzero command `StartFrame` values.
* Nonzero command `EndFrame` values.

The general move effect timeline scale is `2.25`. Values are rounded away from zero so the same clean base files generate the same output every time.

The ball and capture timeline scale is `2.0`. That scale is used by `d230`, most required `ee*` ball or Dynamax transition files, and the six `eg_ball*` files.

Move effects are stored per BSEQ file. The current tool applies deterministic scales to known file groups, but the format means future targeted tuning can be done at individual move effect file level when a specific move needs its own correction.

## Battle Camera Timing

Battle camera clips are GF animation files under:

```text
romfs/bin/battle/waza/camera
```

KM Editor changes managed camera clip `FrameRate` values from `60` to `30` and leaves their keyframes intact. This makes the existing camera paths play over the expected duration when the game is rendering at 60 FPS.

The broad camera pass intentionally excludes these folders:

```text
ballthrow
eg_ball
eg_hokaku
eg_land
hokaku
```

Those folders are tied to ball throw and capture timing. They are not part of the active camera timing pass because broad changes there can disturb the carefully tuned ball, capture, and trainer throw behavior.

## Battle Menu Selector Timing

Battle menu selector motion is stored in SARC archives under:

```text
romfs/bin/appli/battle/bin
```

KM Editor manages supported battle archives that contain:

```text
anim/*_key_select.bflan
```

Inside those BFLAN files, the patch scales `pat1` frame ranges and `FLPA`, `FLVC`, and `FLVI` frame keys by `2.0`. It does not rewrite text, layout geometry, colors, or unrelated battle UI animations.

This is scoped to battle selector motion. It is not a global UI speed patch for every menu in the game.

## Dynamax And Ball Timing

Dynamax uses some of the same move effect sequence folder, plus specific special sequences, but not every file in that area wants the same scale.

The move effect scale `2.25` is used for confirmed effect timing files that otherwise land slightly early at 60 FPS:

```text
ee316 ee326 ee328 ee502
```

The ball and capture scale `2.0` is used for the remaining required set listed above, including `d230`, the `ee101` through `ee113` block, the confirmed `ee3xx` and `ee4xx` transition files, `ee630`, and the six `eg_ball*` files.

The confirmed item effect timing files use the move effect scale. They cover item effect sequences that otherwise play too quickly or land early in the 60 FPS timing package.

This split is intentional. Treating all Dynamax files as one broad multiplier made the throw, ball growth, capture, sound, effects, and UI updates drift in different directions.

The 1.7.0 standard does not install trainer model animation slowdowns, trainer character archive slowdowns, loose trainer character clips, or trainer ball GF camera and object animation overlays. Earlier generated 1.6.0 trainer ball files are now legacy cleanup only.

## Demo And Cinematic Timing

Supported BSEQ files under:

```text
romfs/bin/demo/sequence
```

are managed when they exist in the selected Base RomFS. Demo BSEQ files use the `2.0` timeline scale because they are scripted cinematics rather than battle move effects.

`d010.bseq`, the opening stadium demo, has one extra fix. After scaling, KM Editor zeros the single noone startup lifetime command that caused unstable crowd rendering when it stayed active for the 60 FPS timeline.

`sd9010_title.bseq`, the title screen sequence, is not managed by 60FPS Patch. Scaling that file can leave the title sequence waiting in a state where music continues but the game no longer accepts input. KM Editor 1.6.2 and newer remove exact KM generated title screen demo output from older affected installs, but leave custom title screen files alone.

`sd9110_evolution.bseq` and `sd9111_evolution_after.bseq` are not managed by 60FPS Patch. Scaling those evolution sequences can cause evolution scenes to finish in a bad state. KM Editor 1.7.0 and newer remove exact KM generated evolution demo output from older affected installs, but leave custom evolution files alone.

## Berry Model Animation Timing

Some berry related item effects also use loose GF model animation clips:

```text
romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm
romfs/bin/battle/waza/model/anm/ew752_kinomi.gfbanm
```

KM Editor changes those confirmed clips from frame rate `60` to `30` and leaves their keyframes intact. The patch is deliberately narrow. It does not globally rewrite every loose model animation file in that folder.

## Opening Crowd Fix

`romfs/bin/archive/demo/share/anime/a_pl0110.gfpak` contains the opening stadium audience animation clips. The visible crowd movement is a material `TranslateV0` flipbook, not a normal model animation.

Vanilla stores the relevant clips as 33 keys at 30 FPS. At 60 FPS, fractional sampling can land between atlas rows and show flicker or harsh frame popping. KM Editor expands the two active audience `TranslateV0` vectors to 65 keys and sets those clips to 60 FPS, preserving the vanilla crowd motion while giving the 60 FPS timeline exact samples to read.

This is why the patch does not simply freeze the crowd, lower the clip frame rate, or draw a new motion curve. Those approaches can hide the flicker briefly, but they either make the audience disappear, look static, or move in a way that no longer matches the vanilla flipbook.

## Pokemon Center Recovery

Pokemon Center healing uses object animation clips in:

```text
romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak
```

KM Editor changes these member animations to frame rate `24`:

```text
unit_obj_pc_recovery01_main01_ballput.gfbanm
unit_obj_pc_recovery01_main01_recovery.gfbanm
unit_obj_pc_recovery01_ballflash01_recovery.gfbanm
```

That slows the recovery object timing enough for the heal animation to stay aligned with the 60 FPS timing package.

## Legacy Cleanup

KM Editor 1.6.0 generated some trainer ball and trainer character timing outputs while the timing package was still being refined. The 1.7.0 standard does not use those files as active patch output.

Install and uninstall now scan for older KM generated outputs under:

```text
romfs/bin/battle/waza/camera/ballthrow
romfs/bin/battle/waza/model/anm
romfs/bin/archive/chara/data/tr/anm
romfs/bin/chara/data/tr
```

Those files are deleted only when KM Editor can reproduce the exact old generated bytes from the clean base file. If a file has been changed by another mod, it is left in place.

KM Editor 1.6.2 also removes exact KM generated output for:

```text
romfs/bin/demo/sequence/sd9010_title.bseq
```

That file is cleanup only. It is not part of the active 60FPS Patch timing package.

KM Editor 1.7.0 also removes exact KM generated output for:

```text
romfs/bin/demo/sequence/sd9110_evolution.bseq
romfs/bin/demo/sequence/sd9111_evolution_after.bseq
```

Those files are cleanup only. They are not part of the active 60FPS Patch timing package.

## How This Differs From Other 60 FPS Patches

Other Sword and Shield 60 FPS patches commonly focus on emulator side timing, an IPS patch, or a small executable only frame pacing edit. Those can be useful for testing, but they do not own the full timing package KM Editor is managing here.

KM Editor's 60FPS Patch is different in these practical ways:

1. It patches both `exefs/main` and RomFS timing data.
2. It is build ID gated for Sword and Shield 1.3.2.
3. It uses the reserved region ledger so other KM executable editors know which bytes belong to 60FPS Patch.
4. It installs from the current generated `exefs/main` when present, so non-overlapping supported hooks survive.
5. It uses separate BSEQ scales for move effects, ball and capture transitions, and supported demos.
6. It includes the confirmed opening stadium crowd flipbook fix instead of leaving cinematic crowd assets on vanilla 30 FPS sampling.
7. It includes battle camera timing so camera movement does not run at double speed.
8. It includes battle menu selector timing so battle choices do not feel too responsive at 60 FPS.
9. It includes Pokemon Center recovery object timing.
10. It treats older trainer ball GF overlays as cleanup only rather than continuing to install them.
11. It uninstalls only KM owned timing bytes and deterministic RomFS output instead of deleting the whole generated `main` or sequence folder.

The tradeoff is that it should not be mixed casually with another FPS patch that edits the same timing sites. Pick one owner for the timing package.

## Black Battle Model Safety

Black model silhouettes in battle are usually a sign that the timing package is mixed or partial. The risky state is not "60 FPS" by itself. The risky state is actor animation timing, scheduler timing, move effect timing, and loaded executable bytes disagreeing with each other.

To avoid that failure mode:

* Do not stack another 60 FPS, Dynamic FPS, or emulator IPS patch over this output.
* Do not copy an older `exefs/main` over the output after installing 60FPS Patch.
* Do not install only the ExeFS half or only the RomFS BSEQ half.
* Do not change actor model timing in isolation. The model timing, battle scheduler, and BSEQ scales are paired.
* Do not globally slow the ball and capture camera folders unless you are intentionally retesting throw and capture timing.
* Do not broadly slow trainer character archives or loose trainer body clips. Those are not part of the 1.7.0 standard.
* Do not add the old trainer ball GF camera or object overlays back unless you are intentionally testing them.
* Do not replace the managed `eg`, `es`, `et`, `ew`, `d230`, required `ee`, or supported demo BSEQ files with another mod unless that mod's timing should win.
* Do not replace `d010.bseq` or `a_pl0110.gfpak` with older 60 FPS test files unless you are intentionally testing the opening cinematic again.
* Do not add a generated `sd9010_title.bseq` output. The title screen demo is excluded because scaling it can hang the title sequence.
* Do not add generated `sd9110_evolution.bseq` or `sd9111_evolution_after.bseq` output. The evolution demos are excluded because scaling them can break evolution scene completion.
* Do not try to repair black silhouettes by only halving or restoring model animation speed. That can make battle models, sounds, and move effects disagree even harder.

If black silhouettes appear, remove other FPS patches, restore or remove stale generated `exefs/main` and managed RomFS timing output, then reinstall KM Editor's 60FPS Patch from a clean supported Sword or Shield 1.3.2 base.

## Compatibility

60FPS Patch is a Tool, but it follows the same ownership model as the hook aware Advanced Editors.

It can coexist with supported KM edits that own different regions, including [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Shiny Rate]], [[Type Chart]], [[Fashion Unlock]], [[Dynamax Adventures]], and [[Royal Candy]]. [[Gym Uniform Removal]] writes a separate build ID IPS32 file, so it does not share the generated `exefs/main` bytes.

Other executable editors recognize installed or partial 60FPS Patch bytes as independent ExeFS state. Their uninstall and restore flows preserve generated `exefs/main` when 60FPS Patch is still present.

[[Mod Merger]] does not merge ExeFS files, so it will not combine another mod's `exefs/main` with KM's 60FPS output. It does warn when selected RomFS files overlap the managed timing set. If a merge overwrites those files and KM's timing should win, reinstall 60FPS Patch after the merge.

## Uninstall

Uninstall restores only 60FPS Patch owned output:

* `exefs/main` timing sites are restored from the clean base executable.
* Generated managed RomFS files are deleted only if their bytes still match KM's deterministic 60FPS output.
* Older 1.6.0 trainer ball files are deleted only if their bytes still match KM's legacy generated output.
* Managed RomFS files changed by another mod are left in place and reported instead of being deleted.
* Other supported executable edits are preserved in the generated `exefs/main`.

If every generated executable byte returns to the clean base executable, KM Editor removes the generated `exefs/main` so LayeredFS falls back to base.

## What It Does Not Change

60FPS Patch does not edit save data, `main.npdm`, `main.ro`, `main.data`, non-managed BSEQ files, Pokemon data, move data, trainer data, raid data, battle message text, or non managed battle UI content.

It also does not make every third party FPS patch compatible. If another mod owns the same executable timing sites or the same managed timing files, one timing package has to win.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Sword or Shield 1.3.2 `exefs/main`.

If the game still runs at 30 FPS, make sure the output root contains the generated `exefs/main` and that the mod loader is loading that output.

If battle effects are early or late after merging other mods, reinstall 60FPS Patch so its managed BSEQ timing overlay is written last.

If battle camera movement or battle selector movement feels too fast after merging other mods, reinstall 60FPS Patch so its managed camera and battle UI timing output is written last.

If black battle models appear, treat it as a mixed timing install first. Remove other FPS patches and stale generated timing output before testing unrelated graphics or model files.
