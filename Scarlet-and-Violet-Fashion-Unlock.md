# Scarlet And Violet Fashion Unlock

Fashion Unlock is an Advanced Editor that makes supported dress up ownership checks report unlocked while its generated executable patch is active. It does not add items to a save file or change RomFS fashion records.

## Before You Start

Validate Scarlet or Violet with the matching supported 4.0.0 Base ExeFS and a writable Output Root. This is an executable feature, so it offers only **Output as Standalone**.

KM Editor verifies the selected game, executable build, target instructions, and feature ownership before staging. An unsupported or already modified target is blocked instead of patched by a guessed offset.

The editor identifies whether the current `exefs/main` source is **Base** or **Layered**. Staging and review preserve that exact source. If the source layer changes before apply, KM Editor rejects the stale plan so you can reload, stage, and review it again.

## Install

1. Open Fashion Unlock from Advanced Editors.
2. Choose **Stage Install**.
3. Review the local plan and diagnostics.
4. Apply with **Output as Standalone**.

The editor writes `exefs/main` under the Output Root. The clean Base ExeFS and the save remain unchanged.

## Uninstall And Coexistence

Choose **Stage Uninstall** from the same page. KM Editor restores only Fashion Unlock-owned output. If Type Chart or Hyperspace Bypass is also present in the generated `main`, those separately owned edits are preserved.

When no supported executable edits remain and the generated file matches the clean base, KM Editor removes its generated `exefs/main`.

## Boundaries

Fashion Unlock changes a runtime ownership result. It does not guarantee that every fashion asset is otherwise valid, available for the selected character setup, or correctly described by text data.

If staging is blocked or the patch appears inactive, use [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] to verify the selected game, Base ExeFS version, **Output as Standalone** choice, generated file, and mod priority.
