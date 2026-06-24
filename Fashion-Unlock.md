# Fashion Unlock

Fashion Unlock is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It makes the game's fashion ownership checks return unlocked at runtime, so clothing and fashion items are available without importing a save block through PKHeX.

The base ExeFS file and the user's save file are not modified. KM Editor writes reviewed LayeredFS output after the change is staged, reviewed, and applied.

Scarlet and Violet use a separate page and patch backend: [[Fashion Unlock|Scarlet-and-Violet-Fashion-Unlock]].

## What It Changes

Sword and Shield normally ask the loaded save whether a fashion item is owned. Fashion Unlock changes the two executable ownership getter paths KM has verified, so those checks return unlocked while the LayeredFS output is active.

```mermaid
flowchart LR
    A["Game checks fashion ownership"] --> B["Fashion Unlock getter stub"]
    B --> C["Returns unlocked"]
    C --> D["Fashion item is available"]
```

Gender selection is not needed. The patch runs after the save has loaded, so it affects the active character's fashion ownership checks instead of editing a male or female save block.

Fashion Unlock does not change the trainer model, trainer gender, money, inventory, or save data. Removing the output returns the game to the fashion state stored in the save.

## Target File

Fashion Unlock edits:

`exefs/main`

KM Editor reads the NSO, validates the selected game against the build ID, checks the expected getter bytes, patches only Fashion Unlock owned regions, and writes a generated LayeredFS `exefs/main`.

## Sword And Shield Support

KM Editor supports the Sword and Shield 1.3.2 executable builds used by the current Sw/Sh ExeFS workflows. Sword and Shield use the same patch shape, but the getter offsets are different.

If the selected project game does not match the detected executable build, or if the getter bytes are not vanilla or KM owned, staging is blocked instead of patching a guessed location.

## Patch Shape

Fashion Unlock writes the same tiny stub at each owned getter site:

```text
mov w0, #1
ret
```

The practical result is simple: when the game asks whether a fashion item is owned, the patched getter reports yes.

## Reserved ExeFS Regions

Fashion Unlock owns these `main.text` regions:

| Game | Region | Offset | Length | Purpose |
| --- | --- | ---: | ---: | --- |
| Sword | Direct ownership getter | `0x0143A2B0` | `0x08` | Makes direct fashion ownership checks return unlocked. |
| Sword | Mapped ownership getter | `0x0143A300` | `0x08` | Makes mapped fashion ownership checks return unlocked. |
| Shield | Direct ownership getter | `0x0143A2E0` | `0x08` | Makes direct fashion ownership checks return unlocked. |
| Shield | Mapped ownership getter | `0x0143A330` | `0x08` | Makes mapped fashion ownership checks return unlocked. |

These ranges are separate from [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Royal Candy]], and [[Type Chart]] ranges. Fashion Unlock can share the generated `exefs/main` file with those editors, but it must not share byte ranges with them.

## Install Flow

```mermaid
flowchart TB
    A["Open Fashion Unlock"] --> B["Stage Install"]
    B --> C["Review change plan"]
    C --> D["Apply"]
    D --> E["Generated exefs/main contains Fashion Unlock stubs"]
```

On install, KM Editor:

1. Reads `exefs/main` from the current layered output when present, otherwise from the clean base ExeFS.
2. Confirms the Sword or Shield build ID.
3. Verifies that the selected project game matches the executable build.
4. Checks that each Fashion Unlock getter site is vanilla or already KM owned.
5. Writes only the two Fashion Unlock owned getter stubs for that game.

## Uninstall Flow

Uninstall restores only Fashion Unlock owned bytes:

1. Open Fashion Unlock.
2. Stage Uninstall.
3. Review the change plan.
4. Apply.

During apply, KM Editor restores the Fashion Unlock getter bytes from the clean base `exefs/main`. If other supported executable edits are still present in the generated file, KM keeps that file and preserves them. If the restored generated `exefs/main` matches the base executable, KM removes the generated file so LayeredFS falls back to the clean base.

Uninstall does not touch save data, RomFS files, Bag Hook slots, or Gym Uniform Removal IPS output.

## Relationship To Other Hook Editors

Fashion Unlock is independent:

1. It does not require [[Bag Hook]].
2. It does not use Bag Hook slots.
3. It does not grant items or touch save data.
4. It does not edit RomFS files.
5. It can coexist with [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Royal Candy]], and [[Type Chart]] in the same generated `exefs/main` because each editor owns separate reserved regions.
6. It can coexist with [[Gym Uniform Removal]], which writes a separate build ID IPS32 patch.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If fashion items are still unavailable, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If staging is blocked, confirm that the selected project game matches the base ExeFS. Sword and Shield use different build IDs and different getter offsets.

If another ExeFS editor was installed before Fashion Unlock, Fashion Unlock should preserve it. If another editor disappears after apply, treat that as a bug and include the diagnostics and change plan when reporting it.
