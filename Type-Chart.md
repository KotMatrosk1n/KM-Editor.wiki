# Type Chart

Type Chart is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It edits the game's 18 by 18 type-effectiveness table so users can change how each attacking type interacts with each defending type.

The base ExeFS is not modified. KM Editor writes reviewed LayeredFS output after the change is staged, reviewed, and applied.

## What It Changes

Each chart cell stores one raw effectiveness value:

| Display | Meaning | Raw value |
| --- | --- | ---: |
| blank | Normal effectiveness | `4` |
| `1/2` | Not very effective | `2` |
| `2` | Super effective | `8` |
| `0` | Immune | `0` |

The editor shows the same type order used by the game:

Normal, Fire, Water, Electric, Grass, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock, Ghost, Dragon, Dark, Steel, Fairy.

## Editing Flow

```mermaid
flowchart LR
    A["Open Type Chart"] --> B["Click matchup cell"]
    B --> C["Choose effectiveness"]
    C --> D["Stage Type Chart"]
    D --> E["Review change plan"]
    E --> F["Apply LayeredFS output"]
```

Click a matchup cell and choose Immune, Not Very Effective, Normal, or Super Effective. The cell shows the compact chart value after the choice is made, so Normal returns to a blank cell.

## Target File

Type Chart writes one output:

| Output | Purpose |
| --- | --- |
| `exefs/main` | Updates the type-effectiveness table in the NSO `main.ro` segment. |

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying the edit. If the executable is unsupported, ambiguous, or does not match the selected game, the editor blocks staging instead of patching a guessed table.

## Reserved ExeFS Region

Type Chart owns one `main.ro` region in the supported Sword and Shield 1.3.2 executables:

| Game | Region | Offset | Length | Purpose |
| --- | --- | ---: | ---: | --- |
| Sword | Type-effectiveness table | `0x00743600` | `0x144` | 324 effectiveness bytes for the 18 by 18 chart. |
| Shield | Type-effectiveness table | `0x00743600` | `0x144` | 324 effectiveness bytes for the 18 by 18 chart. |

The patcher verifies that only this table range changes. It preserves:

- The NSO build ID.
- The entire `main.text` segment.
- The entire `main.data` segment.
- The `main.ro` segment size.
- Every `main.ro` byte outside the table.

This allows Type Chart to share `exefs/main` with other supported Advanced Editors without deleting their hooks or payload.

Randomizer can also write this same table when Type Chart randomization is selected. The same build ID checks, legal value checks, and reserved range preservation apply.

## Restore Vanilla

Set changed cells back to their original values, stage, review, and apply. KM Editor writes the vanilla chart values back into the same reserved table range.

This is a restore flow, not a broad cleanup tool. It does not delete unrelated generated `exefs/main` output and it does not uninstall other Advanced Editors.

## Relationship To Other ExeFS Editors

Type Chart is independent:

1. It does not require [[Bag Hook]].
2. It does not use Bag Hook slots.
3. It does not grant items or touch save data.
4. It edits `main.ro`, while [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], and [[Royal Candy]] executable hooks use separate `main.text` ranges.
5. It can coexist with [[Gym Uniform Removal]], which writes a separate build-ID IPS32 patch.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If staging is blocked, check that the selected game matches the validated ExeFS and that the project is using a supported Sword or Shield executable.

If the game still behaves like the vanilla chart, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If another ExeFS editor was installed before Type Chart, Type Chart should preserve it. If another editor disappears after apply, treat that as a bug and include the diagnostics and change plan when reporting it.
