# Legends Z-A Type Chart

Type Chart is an Advanced Editor for the standard 18 by 18 effectiveness table in `exefs/main`. It uses its own stage, review, and apply flow rather than the normal Changes page.

## Quick Workflow

1. Open **Advanced Editors > Type Chart** and confirm that the executable is recognized.
2. Choose **Start Editing** and select the attacker row and defender column you want to change.
3. Stage the chart, review the executable target, and apply it from the Type Chart page.
4. Reopen the editor and confirm the effective cell values.

Rows are attacking types and columns are defending types. For example, to change how a Fire attack affects Water, edit the Fire row at the Water column. Do not reverse the row and column.

## Supported Executable

The verified build ID is `B1F12FD919EAE86AB8A978317677E64BCE443D1F`. Its 324 byte chart begins at `main.ro+0x0019F2A4`.

KM Editor checks the selected game, build identity, chart signature, and table bounds before staging. An unrecognized or conflicting executable produces diagnostics and no write.

## Effectiveness Values

Rows are attacking types and columns are defending types. Each cell supports:

* Immune, stored as `0`.
* Not Very Effective, stored as `2`.
* Normal, stored as `4`.
* Super Effective, stored as `8`.

The chart uses the standard types from Normal through Fairy. Use **Reset to Vanilla Chart**, then stage and apply, to create an explicit base-chart edit. Use **Stage Uninstall** when you want to remove the Type Chart output owned by KM Editor.

## Technical Layout

The editor presents the standard display order, then converts the 18 by 18 matrix back to the executable's type order. In either order, each logical cell is row-major: `attacking type index * 18 + defending type index`.

```mermaid
flowchart LR
    A["Attacking type row"] --> C["One effectiveness cell"]
    B["Defending type column"] --> C
    C --> D["Display-order 18 x 18 matrix"]
    D --> E["Game-order 324-byte chart"]
    E --> F["Reviewed exefs/main write"]
```

Each value is one byte. Changing one cell changes its corresponding chart byte; it does not edit move types, Pokemon types, or other battle parameters. Reset stages all 324 verified vanilla values as one chart edit.

## Output Ownership

Type Chart requires **Standalone** output and writes `exefs/main`. The normal Output for Trinity Mod Manager and Output for Trinity Bypass actions do not apply to this editor.

KM Editor changes only the verified chart range. It never modifies the clean Base ExeFS, and it preserves unrelated executable bytes when their ownership is unambiguous.

After uninstall is staged, review and apply it from this page. KM Editor restores only the owned chart bytes and removes its generated executable when no other supported owned edit remains.

See also: [[Z-A Overview|Legends-Z-A-Overview]], [[Project Setup]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
