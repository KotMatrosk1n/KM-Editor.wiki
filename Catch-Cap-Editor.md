# Catch Cap Editor

## Current Release Status

Catch Cap Editor is work in progress and is not currently available in KM Editor's release UI. It has been hidden from Advanced Editors while the mechanic is researched further.

Do not rely on Catch Cap output from older experimental builds. Testing showed that the trainer-card catch-cap text can change without matching the game's actual wild-capture behavior. For example, a save after the third gym can show a trainer-card catch limit around Lv.28 while still catching a higher-level Wild Area Pokemon. The obedience message is also a separate game rule and should not be treated as proof that the catch cap hook is working.

The sections below document the experimental implementation kept in the codebase for later investigation. They are not instructions for a supported release feature.

## Experimental Design

Catch Cap Editor was designed as an independent Advanced Editor for Sword and Shield badge-level catch caps. It patches `exefs/main` and attempted to expose cap values for badge counts from 0 through 7, while treating badge count 8 as fixed at Lv.100 because the game treats full badge completion as catch any level.

Although the underlying technique is a hook, the user-facing editor is called Catch Cap Editor.

## Target File

Catch Cap edits:

`exefs/main`

KM Editor reads the NSO, decompresses the `.text` segment, validates the expected vanilla instructions or an existing KM marker, patches only the reserved Catch Cap regions, and writes a generated LayeredFS `exefs/main`.

The base ExeFS file is not modified.

## Experimental Cap Table

The experimental table shape was:

| Badge count | Default cap |
| --- | --- |
| 0 | 20 |
| 1 | 25 |
| 2 | 30 |
| 3 | 35 |
| 4 | 40 |
| 5 | 45 |
| 6 | 50 |
| 7 | 55 |
| 8 | 100 |

Badge counts 0 through 7 were editable in the experimental model. Badge count 8 is fixed at 100 in current internal validation, but the feature remains disabled because the hooked logic has not been proven to control all real catch-permission paths in-game.

KM Editor normalizes the table into a nine-byte payload and computes a SHA-256 signature over the canonical cap table. That signature was shown so a user could tell exactly which logic table was installed.

## Reserved ExeFS Regions

Catch Cap owns these `main.text` regions:

| Region | Offset | Length | Purpose |
| --- | ---: | ---: | --- |
| Hook site | `0x013AE3AC` | `0x04` | Branch from the original catch-cap formula tail into the hook. |
| Cap table | `0x013AE3B0` | `0x09` | Nine-byte cap payload. |
| Marker/version | `0x013AE3B9` | `0x07` | `CCHv1`, cap count, and version marker. |
| Reserved metadata | `0x013AE3C0` | `0x08` | Reserved zeroed metadata area. |
| Return target | `0x013AE3C8` | `0x05` | Vanilla epilogue/return target area. |
| Cave 1 | `0x013AE0B4` | `0x0C` | Badge-count clamp. |
| Cave 2 | `0x013AEBE4` | `0x0C` | Cap table address load. |
| Cave 3 | `0x013AD734` | `0x0C` | Cap table byte load and tail restore. |
| Cave 4 | `0x013AF464` | `0x0C` | Overflow clamp to badge index 8. |
| Cave 5 | `0x013AF6B4` | `0x0C` | Reserved fallback cave. |

These ranges are separate from Royal Candy's `0x007...` ranges. Catch Cap and Royal Candy can share the generated `exefs/main` file, but they must not share byte ranges.

## Install Logic

On first install, KM Editor checks:

- The hook-site area is readable in the decompressed `.text`.
- The table location still contains the expected vanilla restore instruction.
- The final epilogue/return area still matches the expected vanilla instructions.
- Required cave regions are empty unless the KM Catch Cap marker is already present.

If the hook is not installed, KM Editor writes:

- An unconditional branch from `0x013AE3AC` to the clamp cave.
- A clamp sequence that limits badge index to 0-8.
- A cap table address load.
- A byte load from the cap table.
- A branch back into the vanilla return path.
- The nine-byte cap table and `CCHv1` marker.

If the hook is already installed, changing values edits only the table bytes and marker payload. In current internal builds, badge count 8 is normalized to Lv.100 and stale older metadata is reported so it can be rewritten.

## Status Detection

The experimental analyzer can report:

- `available`: vanilla catch-cap formula tail is present and can be patched.
- `installed`: KM Catch Cap marker is present.
- `foreign`: the hook site is branched but KM's marker is missing.
- `blocked`: the formula tail or reserved area does not match vanilla or a KM marker.

Foreign and blocked states are intentionally not staged. Executable patches should not guess.

## Uninstall Logic

The experimental implementation has an uninstall flow:

1. Stage Uninstall.
2. Review the change plan.
3. Apply.

During apply, KM Editor restores only the Catch Cap-owned reserved regions from the clean base `exefs/main`.

If Royal Candy is still installed in the generated `exefs/main`, KM Editor keeps the generated file and preserves Royal Candy. If no other independent ExeFS hook remains, KM Editor deletes the generated `exefs/main`, letting LayeredFS fall back to the clean base file.

Catch Cap uninstall does not touch:

- [[Bag Hook]]
- [[Starting Items]]
- Royal Candy Bag Hook slot 1
- Royal Candy RomFS item/text outputs

## Relationship To Other Hook Editors

The experimental Catch Cap hook is independent:

- It does not require Bag Hook.
- It does not use Bag Hook slots.
- It does not depend on Royal Candy.
- It can be installed before or after Royal Candy.
- It can be uninstalled without removing Royal Candy, Bag Hook, or Starting Items.

See [[Hook Architecture]] for the shared reserved-region model.
