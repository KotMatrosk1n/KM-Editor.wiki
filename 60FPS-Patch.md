# 60FPS Patch

60FPS Patch is a Sword and Shield tool that updates supported battle, animation, camera, interface, demo, and field timing so the game can run correctly at 60 frames per second.

## Before You Start

Provide clean Base RomFS and Base ExeFS paths, choose the matching Sword or Shield project, and validate a writable Output Root. The tool supports the verified Sword and Shield 1.3.2 executable builds; it blocks unknown or mixed builds.

If another mod changes battle sequences, camera files, or the same executable timing bytes, decide which output should win before installing.

## How To Use It

1. Open **Tools > 60FPS Patch**.
2. Review the detected status, managed file count, and conflicts.
3. Choose **Install**.
4. Reopen or refresh the tool to confirm the installed status.

Use **Uninstall** to remove only KM-owned 60FPS output.

## What It Writes

The patch combines two kinds of output:

- Targeted timing changes in `exefs/main`.
- Managed RomFS overlays for supported battle sequences, cameras, interface animations, opening/demo timing, selected object animations, and recovery animation data.

Both parts matter. Installing only one can produce animation, camera, or interface timing that no longer matches the new frame rate.

## Output And Compatibility

The installer validates owned bytes and managed files before writing. Uninstall restores only the feature's executable bytes and removes only its recognized RomFS overlays. Other supported ExeFS features remain intact.

[[Mod Merger]] ignores ExeFS but can replace a managed 60FPS RomFS file. If that happens, merge first and reinstall 60FPS Patch afterward when its timing should win.

## Common Problems Or Limits

- **Status is blocked:** the build is unsupported or another mod changed an owned region.
- **Animations are still too fast or slow:** confirm both ExeFS and managed RomFS output are loading.
- **A particular battle or cinematic remains imperfect:** only the verified managed set is supported; unverified experiments are intentionally excluded.
- **Another mod's camera or sequence disappeared:** the two outputs overlap and need an explicit merge order.

Related: [[Mod Merger]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
