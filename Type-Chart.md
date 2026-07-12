# Type Chart

The unprefixed Type Chart page covers Sword and Shield's 18 by 18 type-effectiveness table. Scarlet and Violet and Legends Z-A use their game-specific Type Chart pages.

## Before You Start

Validate matching Base ExeFS for the selected game and a writable Output Root.

## How To Use It

1. Open **Advanced Editors > Type Chart**.
2. Select an attacking-type and defending-type cell.
3. Choose Immune, Not Very Effective, Normal, or Super Effective.
4. Stage, review, and apply the chart.

The stored values are `0` for immune, `2` for half damage, `4` for normal, and `8` for double damage.

## Output And Safety

Type Chart writes only the 324-byte chart in the executable's read-only data segment. It preserves all executable text, data, build identity, and bytes outside the chart. Other supported advanced features therefore remain intact.

Randomizer uses the same owned chart region when Type Chart randomization is selected. The last applied chart output wins.

## Common Problems Or Limits

- **The chart is still vanilla:** confirm the generated executable in Output Root is loading.
- **Staging is blocked:** the build is unsupported or the chart range is not recognized.
- **A prior randomized chart disappeared:** applying a manually staged chart replaces that same table.

Related: [[Randomizer]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
