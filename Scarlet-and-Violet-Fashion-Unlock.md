# Fashion Unlock

This Scarlet and Violet page covers the Advanced Editor that unlocks dress-up ownership checks at runtime without editing the save file.

It is separate from [[Fashion Unlock]] because Scarlet and Violet use different executable builds and a different patch backend from Sword and Shield.

## What It Shows

* Current install state for the selected Scarlet or Violet `exefs/main`.
* Build and game mismatch diagnostics before staging.
* Install and uninstall actions inside the Fashion Unlock page.
* Review details for the executable output it owns.

## What It Changes

Fashion Unlock inspects `exefs/main`, validates that the executable belongs to the selected Scarlet or Violet project, and patches KM-owned dress-up ownership check regions so the runtime check reports unlocked while the generated output is active.

The base ExeFS file and the user's save file are not modified.

```mermaid
flowchart LR
    A["Game checks dress-up ownership"] --> B["Fashion Unlock patch"]
    B --> C["Reports unlocked"]
    C --> D["Dress-up item is available"]
```

## Install Flow

1. Open Fashion Unlock from Advanced Editors.
2. Stage Install.
3. Review the change plan.
4. Apply.

Fashion Unlock keeps review and apply inside its own Advanced Editor flow. Pending Fashion Unlock edits are not mixed with normal data editor rows.

## Uninstall Flow

Uninstall restores only Fashion Unlock owned bytes:

1. Open Fashion Unlock.
2. Stage Uninstall.
3. Review the change plan.
4. Apply.

If another supported Scarlet and Violet executable editor is still installed in the generated `exefs/main`, KM Editor keeps that file and preserves the other editor's owned bytes. If restoring Fashion Unlock makes the generated file match the base executable, KM Editor removes the generated file.

## Output Mode

Fashion Unlock writes `exefs/main`, so it requires standalone LayeredFS output mode. RomFS-only Scarlet and Violet output modes are not valid for this editor.

## Relationship To Other Advanced Editors

Fashion Unlock is independent from [[Type Chart|Scarlet-and-Violet-Type-Chart]] and [[Hyperspace Bypass]]. Each supported Scarlet and Violet executable editor owns its own byte regions and validates the selected game before staging.

## When To Use This

* Unlocking dress-up ownership checks without editing save data.
* Keeping executable edits in reviewed, owned regions.
* Installing and uninstalling without removing unrelated supported Scarlet and Violet executable edits.

## Troubleshooting

If staging is blocked, confirm that the selected project game matches the base ExeFS and that `exefs/main` is readable.

If dress-up items still behave like the unpatched game, make sure the generated `exefs/main` exists under the output root and that your mod loader is loading that output.
