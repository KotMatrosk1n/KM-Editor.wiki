# Hyperspace Bypass

Hyperspace Bypass is an Advanced Editor for Pokemon Scarlet and Pokemon Violet projects. It lets any Pokemon pass the battle runtime gate for Hyperspace Hole and Hyperspace Fury.

The base ExeFS is not modified. KM Editor writes reviewed LayeredFS output after the patch is staged, reviewed, and applied from inside the editor.

## Current Support

Hyperspace Bypass supports the Scarlet and Violet 4.0.0 executables used by the current Scarlet and Violet ExeFS workflow.

| Game | Build ID | Patch site |
| --- | --- | --- |
| Pokemon Scarlet 4.0.0 | `421C5411B487EB4D049DD065FEC9547773E8E598` | `main.text+0x02873A50` |
| Pokemon Violet 4.0.0 | `709BFD66115298640155FCC4979DBA151C7CC79A` | `main.text+0x02873A50` |

If the selected project game does not match the detected executable build, staging is blocked instead of applying offsets for the wrong game.

## What It Changes

Hyperspace Hole and Hyperspace Fury have a runtime user gate in `exefs/main`. Vanilla Scarlet and Violet only let the matching Hoopa form pass that gate.

Hyperspace Bypass changes the gate branch so the move user continues through the existing success path. It does not edit move data, learnsets, personal data, save data, animations, text, or Pokemon forms.

## Editing Flow

```mermaid
flowchart LR
    A["Open Hyperspace Bypass"] --> B["Stage install"]
    B --> C["Review change plan"]
    C --> D["Apply LayeredFS output"]
```

This editor keeps its staging, validation, output plan, and diagnostics on the Hyperspace Bypass page. Pending edits are not sent to [[Changes and Apply]].

If you leave the editor with pending Hyperspace Bypass edits, KM Editor prompts you to apply or discard them first.

## Target File

Hyperspace Bypass writes one output:

| Output | Purpose |
| --- | --- |
| `exefs/main` | Updates the Hyperspace move user gate in the NSO `main.text` segment. |

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying the edit. If the executable is unsupported, ambiguous, or does not match the selected game, the editor blocks staging instead of patching a guessed site.

## Instruction Details

The patch is a four byte edit in the decompressed NSO `main.text` segment:

| Field | Value |
| --- | --- |
| Region ID | `hyperspace-hoopa-runtime-gate` |
| Segment offset | `main.text+0x02873A50` |
| Length | `0x04` |
| Vanilla bytes | `1F 41 0B 71` |
| Vanilla instruction | `0x710B411F`, the Hoopa species compare |
| Patched bytes | `1A 00 00 14` |
| Patched instruction | `0x1400001A`, branch to the existing success path |

The offset is a `main.text` offset after the NSO is parsed and decompressed. It is not a raw file offset in the compressed `main` file. KM Editor handles that mapping automatically when it reads and writes `exefs/main`.

The vanilla instruction compares the move user species against Hoopa's species id. The patched instruction is an unconditional branch that skips that compare path and lands on the same success route the game already uses when the vanilla Hoopa check passes.

## How The Site Was Identified

The useful trail is the move specific battle use logic, not the move data table itself.

Hyperspace Hole and Hyperspace Fury can be found by searching for code that handles those move ids and then following the nearby runtime user checks. Around that logic, the game checks the current battler's species and form before allowing the Hyperspace behavior to continue. The species check uses Hoopa's species id, so the four byte compare at `main.text+0x02873A50` is a stable anchor once the correct 4.0.0 executable build is loaded.

A hex editor can verify the bytes once `main.text` is available from the decompressed NSO. In HxD, the vanilla instruction appears as:

```text
1F 41 0B 71
```

KM Editor replaces only those four bytes with:

```text
1A 00 00 14
```

## Why The Branch Works

The patch does not invent a new handler. It reuses the game's existing success path.

Vanilla behavior is:

1. The move reaches the Hyperspace runtime gate.
2. The game compares the user species and form against the allowed Hoopa case.
3. If the check passes, execution continues to the move's normal success path.
4. If the check fails, the user is rejected by that runtime gate.

The patched branch sends execution directly to the existing success path at that same gate. Because the rest of the move code is unchanged, PP, move selection, animation, damage handling, and other battle systems still run through the normal game logic.

## Output Mode

Hyperspace Bypass writes standalone LayeredFS output:

```text
exefs/main
```

Trinity Mod Manager output is not available for this editor because the patch targets ExeFS. Trinity output is for supported RomFS output packaging.

## Reserved ExeFS Region

Hyperspace Bypass owns the small Scarlet and Violet `main.text` instruction range that controls the Hyperspace move user gate.

The patcher verifies that only the owned bytes change. It preserves:

* The NSO build ID.
* The entire `main.ro` segment.
* The entire `main.data` segment.
* The `main.text` segment size.
* Every `main.text` byte outside the Hyperspace Bypass reserved range.

That lets Hyperspace Bypass share `exefs/main` with other supported executable editors when they own separate regions.

## Restore Vanilla

Use the uninstall flow inside Hyperspace Bypass, then review and apply. KM Editor restores the owned instruction from the clean base `exefs/main`.

Restore checks that the current output has the installed branch, the base and output files have the same build ID, and the clean base file still has the vanilla Hoopa species compare at `main.text+0x02873A50`.

This is a restore flow, not a broad cleanup tool. It does not delete unrelated generated `exefs/main` output and it does not uninstall other Advanced Editors.

## What It Does Not Change

Hyperspace Bypass does not teach moves, change legality, change learnsets, alter PP, change move effects, edit Pokemon data, or change Hoopa forms.

It only changes whether the battle runtime gate rejects a non Hoopa user after the move is selected by normal game logic.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Scarlet or Violet 4.0.0 `exefs/main`.

If the moves still fail for another Pokemon, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If a Pokemon cannot select the move, check learnsets, move assignment, or party data separately. Hyperspace Bypass changes the runtime gate after move selection, not how the Pokemon learns the move.
