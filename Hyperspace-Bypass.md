# Scarlet And Violet Hyperspace Bypass

Hyperspace Bypass is an Advanced Editor that lets any Pokemon pass the supported runtime user gate for Hyperspace Hole and Hyperspace Fury.

Use it when the moves are already part of a valid custom setup and only the supported user restriction is stopping them. The page owns its own install, review, apply, and uninstall workflow.

## Before You Start

Validate Scarlet or Violet with the matching supported 4.0.0 Base ExeFS and a writable Output Root. This is an executable feature, so it offers only **Output as Standalone**.

KM Editor verifies the game, executable build, target instruction, and feature ownership before staging. An unknown or already modified target is blocked instead of patched by a guessed offset.

The editor identifies whether the current `exefs/main` source is **Base** or **Layered**. A layered source can contain other supported executable edits. Staging and review bind the plan to that exact source. If the source layer changes before apply, KM Editor rejects the stale plan so you can reload, stage, and review it again.

## What The Bypass Changes

The patch redirects the supported move-user check through the existing success path. It changes only that battle gate; it does not replace either move's data.

```mermaid
flowchart LR
    A["Pokemon attempts a supported move"] --> B["Runtime user gate"]
    B -->|Without bypass| C["Normal allow or reject result"]
    B -->|Bypass installed| D["Existing success path"]
    D --> E["The rest of the move resolves normally"]
```

It does not:

* Teach either move to a Pokemon.
* Change move power, accuracy, animation, or text.
* Change learnsets, forms, personal data, or save data.
* Make an otherwise invalid custom move setup complete.

Use the appropriate data editors for those separate changes.

## Install Or Remove The Patch

1. Open **Advanced Editors > Hyperspace Bypass**.
2. Choose **Stage Install**.
3. Review the local plan and diagnostics.
4. Apply with **Output as Standalone**.

Use **Stage Uninstall** to restore only Hyperspace Bypass-owned output. Type Chart, Fashion Unlock, and other supported executable edits remain intact. If no supported executable edits remain, KM Editor removes its generated `exefs/main`.

## Executable Ownership

KM Editor verifies the reviewed Base or Layered source, changes only the Hyperspace Bypass-owned four-byte instruction in `main.text`, and preserves every other supported owned region. The target is a segment-relative location after the executable is parsed and decompressed, not a raw offset that users need to calculate in the stored file.

The executable build identity, segment sizes, `main.ro`, `main.data`, and every `main.text` byte outside the owned instruction are preserved. For example, uninstalling the bypass from a layered `main` that also contains Fashion Unlock restores the move gate without removing the fashion edit.

An unknown target, a target changed after review, or a conflicting modification blocks the write. This is why the page needs a fresh stage and review after the active source layer changes.

## Output And Limits

The editor writes `exefs/main` under the Output Root and leaves the clean Base ExeFS untouched. It does not use the normal [[Changes and Apply]] queue.

The bypass runs after normal move selection reaches the supported runtime gate. It does not make an unavailable move selectable. PP use, animation, damage, and the remaining move logic continue through their existing paths after the gate succeeds.

If the result is not active, verify the selected game, Base ExeFS version, **Output as Standalone** choice, generated file, and mod priority through [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].
