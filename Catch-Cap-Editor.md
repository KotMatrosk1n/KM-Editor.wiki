# Catch Cap Editor

Catch Cap Editor is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It changes the badge based wild catch caps in `exefs/main` and writes the patched file to the LayeredFS output root.

The base ExeFS file is not modified.

## Sword And Shield Support

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying Catch Cap output.

Sword and Shield use the same Catch Cap behavior, but the executable hook sites are not byte-for-byte interchangeable. KM Editor chooses the Sword or Shield layout from the detected build ID, regenerates the branch instructions for that layout, and blocks mixed-game projects instead of patching the wrong executable.

For Shield projects, use KM Editor 1.2.0 or newer. Earlier output could describe a Catch Cap install without using the verified Shield executable layout.

## What It Changes

Catch Cap Editor controls the level cap used by the game's badge based catch permission logic:

```mermaid
flowchart LR
    A["Badge count"] --> B["Catch Cap table"]
    B --> C["Trainer card display"]
    B --> D["Runtime capture gate"]
    C --> E["Displayed cap"]
    D --> F["Actual wild catch permission"]
```

- Badge counts 0 through 7 are editable.
- Badge count 8 is locked at Lv.100 because the game treats full badge completion as catch any level.
- The editor patches both the trainer card display path and the runtime capture gate.

That last point matters. Older Catch Cap output only changed the display formula. The trainer card could show the edited level while the real wild capture check still used the vanilla game logic. Current Catch Cap output upgrades that older display only hook by adding the runtime capture gate patch.

Obedience is a separate game rule. The trainer card obedience message is not proof that Catch Cap is installed or working.

## Target File

Catch Cap edits:

`exefs/main`

KM Editor reads the NSO, decompresses the `.text` segment, validates the expected vanilla instructions or an existing KM marker, patches only the reserved Catch Cap regions, and writes a generated LayeredFS `exefs/main`.

## Safe To Add Or Remove Mid Game

Catch Cap can be installed, changed, or uninstalled safely throughout a playthrough. It does not grant items, does not write save data, and does not depend on a fresh start. It only changes the generated ExeFS file that LayeredFS loads.

That makes it different from Bag Hook, Royal Candy, and Starting Items. Those workflows can affect inventory or depend on startup grants, so they are best treated as install and keep changes for a fresh or early save.

## Cap Table

The vanilla table shape is:

| Badge count | Vanilla cap |
| --- | ---: |
| 0 | 20 |
| 1 | 25 |
| 2 | 30 |
| 3 | 35 |
| 4 | 40 |
| 5 | 45 |
| 6 | 50 |
| 7 | 55 |
| 8 | 100 |

KM Editor exposes badge counts 0 through 7 for editing. Badge count 8 stays locked at Lv.100 in the UI and in validation.

The editor normalizes the table into a nine byte payload and computes a SHA-256 signature over the canonical cap table. That signature lets you tell exactly which cap table is installed.

## Reserved ExeFS Regions

Catch Cap owns these `main.text` regions:

| Region | Offset | Length | Purpose |
| --- | ---: | ---: | --- |
| Display hook site | `0x013AE3AC` | `0x04` | Branch from the display catch cap formula tail into the hook. |
| Cap table | `0x013AE3B0` | `0x09` | Nine byte cap payload for badge counts 0-8. |
| Marker/version | `0x013AE3B9` | `0x07` | `CCHv1`, cap count, and version marker. |
| Reserved metadata | `0x013AE3C0` | `0x08` | Reserved zeroed metadata area. |
| Display return target | `0x013AE3C8` | `0x05` | Vanilla epilogue/return target area. |
| Runtime capture gate | `0x013AE3DC` | `0x18` | Inline runtime capture gate table lookup. |
| Cave 1 | `0x013AE0B4` | `0x0C` | Badge count clamp. |
| Cave 2 | `0x013AEBE4` | `0x0C` | Cap table address load. |
| Cave 3 | `0x013AD734` | `0x0C` | Cap table byte load and tail restore. |
| Cave 4 | `0x013AF464` | `0x0C` | Overflow clamp to badge index 8. |
| Cave 5 | `0x013AF6B4` | `0x0C` | Reserved fallback cave. |

These ranges are separate from Royal Candy's `0x007...` ranges. Catch Cap and Royal Candy can share the generated `exefs/main` file, but they must not share byte ranges.

## Install Logic

On first install, KM Editor checks:

- The display hook site area is readable in the decompressed `.text`.
- The cap table location still contains the expected vanilla restore instruction.
- The display return area still matches the expected vanilla instructions.
- The runtime capture gate is vanilla or already patched by KM.
- Required cave regions are empty unless the KM Catch Cap marker is already present.

If the hook is not installed, KM Editor writes:

- An unconditional branch from `0x013AE3AC` to the display hook cave.
- A clamp sequence that limits badge index to 0-8.
- A cap table address load.
- A byte load from the cap table.
- A branch back into the vanilla display return path.
- The nine byte cap table and `CCHv1` marker.
- An inline runtime capture gate patch at `0x013AE3DC` that uses the same cap table.

If a legacy display only Catch Cap hook is installed, staging and applying Catch Cap values upgrades it by adding the runtime capture gate patch. Changing values after install edits the cap table payload; badge count 8 is still normalized to Lv.100.

## Status Detection

The analyzer can report:

- `available`: the vanilla display formula and runtime capture gate are present and can be patched.
- `installed`: the KM Catch Cap marker is present and the runtime capture gate is patched.
- `foreign`: the hook site is branched but KM's marker is missing.
- `blocked`: the formula tail, runtime gate, or reserved area does not match vanilla or a KM marker.

Foreign and blocked states are intentionally not staged. Executable patches should not guess.

## Uninstall Logic

The uninstall flow is:

1. Stage Uninstall.
2. Review the change plan.
3. Apply.

During apply, KM Editor restores only the regions owned by Catch Cap from the clean base `exefs/main`, including the runtime capture gate.

If Royal Candy is still installed in the generated `exefs/main`, KM Editor keeps the generated file and preserves Royal Candy. If no other independent ExeFS hook remains, KM Editor deletes the generated `exefs/main`, letting LayeredFS fall back to the clean base file.

Catch Cap uninstall does not touch:

- [[Bag Hook]]
- [[Starting Items]]
- [[Gym Uniform Removal]]
- Royal Candy Bag Hook slot 1
- Royal Candy RomFS item/text outputs

## Relationship To Other Hook Editors

Catch Cap Editor is independent:

- It does not require Bag Hook.
- It does not use Bag Hook slots.
- It does not depend on Royal Candy.
- It can be installed, changed, or uninstalled safely at any point in the game.
- It can be installed before or after Royal Candy.
- It can be uninstalled without removing Gym Uniform Removal, Royal Candy, Bag Hook, or Starting Items.

See [[Hook Architecture]] for the shared reserved region model.
