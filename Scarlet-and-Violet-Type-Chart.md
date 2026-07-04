# Type Chart

Type Chart is an Advanced Editor for Pokemon Scarlet and Pokemon Violet projects. It edits the game's 18 by 18 type effectiveness table so users can change how each attacking type interacts with each defending type.

The base ExeFS is not modified. KM Editor writes reviewed LayeredFS output after the change is staged, reviewed, and applied from inside the editor.

This page is separate from [[Type Chart]] because Scarlet and Violet use their own executable builds and their own editor backend.

## Current Support

Type Chart supports the Scarlet and Violet 4.0.0 executables used by the current Scarlet and Violet ExeFS workflow.

* Pokemon Scarlet 4.0.0 uses build ID `421C5411B487EB4D049DD065FEC9547773E8E598`.
* Pokemon Violet 4.0.0 uses build ID `709BFD66115298640155FCC4979DBA151C7CC79A`.
* Both supported builds use `main.ro+0x0082286C` for the chart table.

If the selected project game does not match the detected executable build, staging is blocked instead of applying offsets for the wrong game.

## What It Shows

* The 18 by 18 type effectiveness table.
* Current effectiveness values for attacker and defender type pairs.
* Diagnostics when the selected `exefs/main` build is not recognized.
* Review and apply state inside the Type Chart page.

## What It Changes

Each chart cell stores one raw effectiveness value.

* Blank means normal effectiveness and writes raw value `4`.
* `1/2` means not very effective and writes raw value `2`.
* `2` means super effective and writes raw value `8`.
* `0` means immune and writes raw value `0`.

The editor shows the standard 18 type order:

Normal, Fire, Water, Electric, Grass, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock, Ghost, Dragon, Dark, Steel, Fairy.

Stellar is not exposed by this editor because the patched table is the standard 18 type interaction chart.

## Editing Flow

Open Type Chart from Advanced Editors, click a matchup cell, choose Immune, Not Very Effective, Normal, or Super Effective, then stage the chart.

Review and Apply stay inside the Type Chart page. Pending Type Chart edits are not sent to [[Changes and Apply]].

If you leave the editor with pending Type Chart edits, KM Editor prompts you to apply or discard them first.

## Target File

Type Chart writes one output:

`exefs/main`

The output updates the type effectiveness table in the NSO `main.ro` segment. KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying the edit. If the executable is unsupported, ambiguous, or does not match the selected game, the editor blocks staging instead of patching a guessed table.

## Reserved ExeFS Region

Type Chart owns one Scarlet and Violet `main.ro` region:

* Region ID: `type-chart-sv`
* Segment offset: `main.ro+0x0082286C`
* Length: `0x144`
* Purpose: 324 effectiveness bytes for the 18 by 18 chart

The patcher verifies that only the owned table range changes. It preserves:

* The NSO build ID.
* The entire `main.text` segment.
* The entire `main.data` segment.
* The `main.ro` segment size.
* Every `main.ro` byte outside the table.

This lets Type Chart share `exefs/main` with other supported Scarlet and Violet executable editors when they own separate regions.

## Restore Vanilla

Use Reset to Vanilla Chart, then stage, review, and apply. KM Editor writes the vanilla chart values back into the same reserved table range.

## Uninstall

Use Stage Uninstall, then review and apply. KM Editor restores only the Type Chart owned bytes from the clean base `exefs/main`.

If Type Chart was the only generated executable edit, KM Editor removes the generated `exefs/main` output. If another supported Advanced Editor is still installed, KM Editor keeps `exefs/main` and preserves the other editor's owned bytes.

This is a Type Chart cleanup flow. It does not uninstall [[Hyperspace Bypass]] or any other Advanced Editor.

## Relationship To Other ExeFS Editors

Type Chart is independent:

1. It does not edit Pokemon, moves, learnsets, trainer data, text, or save data.
2. It edits `main.ro`, while [[Hyperspace Bypass]] uses a separate `main.text` range.
3. It can coexist with other supported Scarlet and Violet executable editors that use their own reserved regions.
4. It is separate from the Sword and Shield [[Type Chart]] backend even though the visible editor layout is the same.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Scarlet or Violet 4.0.0 `exefs/main`.

If the game still behaves like the vanilla chart, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If another ExeFS editor was installed before Type Chart, Type Chart should preserve it. If another editor disappears after apply or uninstall, treat that as a bug and include the diagnostics and change plan when reporting it.
