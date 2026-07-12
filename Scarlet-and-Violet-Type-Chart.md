# Scarlet And Violet Type Chart

Type Chart is an Advanced Editor for the standard 18 by 18 Scarlet and Violet type effectiveness table.

## Before You Start

Validate Scarlet or Violet with the matching supported 4.0.0 Base ExeFS and a writable Output Root. This is an executable feature, so it offers only **Output as Standalone**.

KM Editor validates the selected game, executable build, original chart, table boundaries, and feature ownership before staging.

## Effectiveness Values

| Editor value | Raw value | Meaning |
| --- | --- | --- |
| Immune | `0` | No damage from the type matchup |
| Not Very Effective | `2` | Half effectiveness |
| Normal | `4` | Normal effectiveness |
| Super Effective | `8` | Double effectiveness |

Rows are attacking types and columns are defending types. The editor uses the standard order from Normal through Fairy. Stellar is not part of this 18 type table and is not exposed.

## How To Use It

1. Open **Advanced Editors > Type Chart**.
2. Select an attacker row and defender column.
3. Choose the effectiveness value.
4. Stage the chart, review the local plan, and apply with **Output as Standalone**.

**Reset to Vanilla Chart** restores every visible cell to the supported base chart before staging.

## Ownership Safety

The editor writes only its chart region in `exefs/main`. Install, reset, and uninstall preserve supported Fashion Unlock and Hyperspace Bypass edits.

Stage Uninstall to restore the owned chart bytes from the clean Base ExeFS. If no other supported executable edit remains, KM Editor removes its generated `exefs/main`; otherwise it keeps the file with the other edits intact.

Type Chart does not change Pokemon types, move types, abilities, text, or scripted battle rules. Those remain separate data sources.

It does not create normal pending rows in [[Changes and Apply]]. If staging is blocked or the result is inactive, see [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].
