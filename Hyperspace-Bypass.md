# Scarlet And Violet Hyperspace Bypass

Hyperspace Bypass is an Advanced Editor that lets any Pokemon pass the supported runtime user gate for Hyperspace Hole and Hyperspace Fury.

## Before You Start

Validate Scarlet or Violet with the matching supported 4.0.0 Base ExeFS and a writable Output Root. This is an executable feature, so it offers only **Output as Standalone**.

KM Editor verifies the game, executable build, target instruction, and feature ownership before staging. An unknown or already modified target is blocked instead of patched by a guessed offset.

The editor identifies whether the current `exefs/main` source is **Base** or **Layered**. Staging and review preserve that exact source. If the source layer changes before apply, KM Editor rejects the stale plan so you can reload, stage, and review it again.

## What The Bypass Changes

The patch sends the supported move user check through the game's existing success path. It changes only that battle gate.

It does not:

* Teach either move to a Pokemon.
* Change move power, accuracy, animation, or text.
* Change learnsets, forms, personal data, or save data.
* Make an otherwise invalid custom move setup complete.

Use the appropriate data editors for those separate changes.

## How To Use It

1. Open **Advanced Editors > Hyperspace Bypass**.
2. Choose **Stage Install**.
3. Review the local plan and diagnostics.
4. Apply with **Output as Standalone**.

Use **Stage Uninstall** to restore only Hyperspace Bypass-owned output. Type Chart, Fashion Unlock, and other supported executable edits remain intact. If no supported executable edits remain, KM Editor removes its generated `exefs/main`.

## Output And Limits

The editor writes `exefs/main` under the Output Root and leaves the clean Base ExeFS untouched. It does not use the normal [[Changes and Apply]] queue.

If the result is not active, verify the selected game, Base ExeFS version, **Output as Standalone** choice, generated file, and mod priority through [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].
