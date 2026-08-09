# Scarlet And Violet Fashion Unlock

Fashion Unlock is an Advanced Editor that makes supported dress-up ownership checks report unlocked while its generated executable patch is active. It does not add items to a save or edit RomFS fashion records.

Use it when you want the runtime ownership check bypassed for a supported Scarlet or Violet project. Install, review, apply, and uninstall all happen on this page.

## Before You Start

Validate Scarlet or Violet with the matching supported 4.0.0 Base ExeFS and a writable Output Root. This is an executable feature, so it offers only **Output as Standalone**.

KM Editor verifies the selected game, executable build, target instructions, and feature ownership before staging. An unsupported or already modified target is blocked instead of patched by a guessed offset.

The editor identifies whether the current `exefs/main` source is **Base** or **Layered**. A layered source can already contain another supported executable edit. Staging and review bind the plan to that exact source. If the source layer changes before apply, KM Editor rejects the stale plan so you can reload, stage, and review it again.

## Install Or Remove The Patch

1. Open Fashion Unlock from Advanced Editors.
2. Choose **Stage Install**.
3. Review the local plan and diagnostics.
4. Apply with **Output as Standalone**.

To remove it, choose **Stage Uninstall**, review the restoration, and apply again. The clean Base ExeFS and the save remain unchanged in both directions.

## What Happens Technically

Fashion Unlock changes one owned eight-byte region in `main.text`. KM Editor does not rebuild `main` from a feature-specific template. It starts from the reviewed Base or Layered source, verifies the expected bytes, changes only the Fashion Unlock region, and writes the composed result below the Output Root. The executable build identity, segment sizes, other segments, and bytes outside that region are preserved.

```mermaid
flowchart LR
    A{"Current main source"} -->|Base| B["Verify supported build and owned region"]
    A -->|Layered| B
    B --> C["Install or restore Fashion Unlock bytes"]
    C --> D["Preserve other supported owned regions"]
    D --> E["Write exefs/main as Standalone output"]
```

For example, suppose the layered `main` already contains a reviewed Type Chart edit. Installing Fashion Unlock keeps that chart. Later uninstalling Fashion Unlock restores only its ownership check while the Type Chart region remains unchanged.

If Type Chart or Hyperspace Bypass is also present in the generated `main`, those separately owned edits are preserved. When no supported executable edits remain and the generated file matches the clean base, KM Editor removes its generated `exefs/main`.

## Boundaries And Troubleshooting

Fashion Unlock changes a runtime ownership result. It does not guarantee that every fashion asset is otherwise valid, available for the selected character setup, or correctly described by text data.

If staging is blocked or the patch appears inactive, use [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] to verify the selected game, Base ExeFS version, **Output as Standalone** choice, generated file, and mod priority.
