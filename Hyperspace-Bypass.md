# Hyperspace Bypass

Hyperspace Bypass is an Advanced Editor for Pokemon Scarlet and Pokemon Violet projects. It lets any Pokemon pass the battle runtime gate for Hyperspace Hole and Hyperspace Fury.

The base ExeFS is not modified. KM Editor writes reviewed LayeredFS output after the patch is staged, reviewed, and applied from inside the editor.

## Current Support

Hyperspace Bypass supports the Scarlet and Violet 4.0.0 executables used by the current Scarlet and Violet ExeFS workflow.

If the selected project game does not match the detected executable build, staging is blocked instead of applying offsets for the wrong game.

## What It Changes

Hyperspace Hole and Hyperspace Fury have a runtime user gate in `exefs/main`. Vanilla Scarlet and Violet only let the matching Hoopa form pass that gate.

Hyperspace Bypass changes the gate branch so the move user continues through the existing success path. It does not edit move data, learnsets, personal data, save data, animations, text, or Pokemon forms.

## Patch Model

KM Editor treats Hyperspace Bypass as a one instruction patch inside the `main.text` segment. It looks for a verified Scarlet or Violet 4.0.0 NSO build ID, checks that the owned location still contains either the vanilla Hoopa species compare or the KM owned bypass branch, and blocks staging if the bytes are unknown.

Install replaces the vanilla compare instruction with a branch to the existing success return. Uninstall copies the original instruction back from the clean base `exefs/main`, but only after the current output is recognized as the KM owned branch.

The patcher verifies the output after writing. The build ID, `main.ro`, `main.data`, `main.text` size, and every `main.text` byte outside the owned range must match the input.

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

This is a restore flow, not a broad cleanup tool. It does not delete unrelated generated `exefs/main` output and it does not uninstall other Advanced Editors.

## What It Does Not Change

Hyperspace Bypass does not teach moves, change legality, change learnsets, alter PP, change move effects, edit Pokemon data, or change Hoopa forms.

It only changes whether the battle runtime gate rejects a non Hoopa user after the move is selected by normal game logic.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Scarlet or Violet 4.0.0 `exefs/main`.

If the moves still fail for another Pokemon, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If a Pokemon cannot select the move, check learnsets, move assignment, or party data separately. Hyperspace Bypass changes the runtime gate after move selection, not how the Pokemon learns the move.
