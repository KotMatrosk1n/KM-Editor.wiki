# ExeFS Patches

ExeFS Patches is an advanced workflow for validating ExeFS `main` compatibility and staging mapped executable patches. It is deliberately picky, because executable patches are not the place for vibes-based editing.

## What It Shows

- ExeFS segment hashes and validation status.
- Patch list with names, status, checks, offsets, expected values, actual values, notes, and source information.
- Compatibility diagnostics for the selected game.

## What It Can Do

- Validate that the selected ExeFS matches expected patch anchors.
- Stage mapped ExeFS patches.
- Show why a patch is unavailable or unsafe.

## Good For

- Applying supported executable patches.
- Checking whether the selected game version can accept a patch.
- Diagnosing ExeFS mismatch problems.

## Notes

ExeFS patching is intentionally guarded. Patches only stage when validation says the loaded executable data matches the expected anchors.
