# Scarlet And Violet Type Chart

Type Chart is an Advanced Editor for the standard 18 by 18 Scarlet and Violet type effectiveness table.

Pick an attacking type by row, pick a defending type by column, set the matchup, then stage and review the complete chart. The editor writes an executable patch, not Pokemon or move data.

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

The table contains 324 one-byte cells in row-major order: 18 defender values for the first attacking type, then 18 for the next attacker, and so on. KM Editor exposes only the four supported encodings above.

For example, changing one cell in the Fire attacker row and Grass defender column changes only that matchup. It does not change the Fire type assigned to a move or the Grass type assigned to a Pokemon.

## How To Use It

1. Open **Advanced Editors > Type Chart**.
2. Select an attacker row and defender column.
3. Choose the effectiveness value.
4. Stage the chart, review the local plan, and apply with **Output as Standalone**.

**Reset to Vanilla Chart** restores every visible cell to the supported base chart before staging.

## How The Grid Becomes Output

```mermaid
flowchart LR
    A["Attacker row"] --> C["One effectiveness cell"]
    B["Defender column"] --> C
    C --> D["Raw value 0, 2, 4, or 8"]
    D --> E["Reviewed 18 x 18 chart region"]
    E --> F["Standalone exefs/main"]
```

Staging carries the complete reviewed chart region so KM Editor can verify its boundaries and source before writing. It does not create normal pending rows in [[Changes and Apply]].

## Ownership Safety

The editor writes only its owned 324-byte `main.ro` chart region in `exefs/main`. The executable build identity, `main.text`, `main.data`, segment sizes, and every `main.ro` byte outside the chart are preserved. Install, reset, and uninstall also preserve supported Fashion Unlock and Hyperspace Bypass edits.

Stage Uninstall to restore the owned chart bytes from the clean Base ExeFS. If no other supported executable edit remains, KM Editor removes its generated `exefs/main`; otherwise it keeps the file with the other edits intact.

Type Chart does not change Pokemon types, move types, abilities, text, or scripted battle rules. Those remain separate data sources. If staging is blocked or the result is inactive, see [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]].
