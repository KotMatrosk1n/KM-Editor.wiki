# Type Chart

This page covers Sword and Shield's 18 by 18 type-effectiveness table. Scarlet and Violet and Legends Z-A use their game-specific Type Chart pages.

[Legends Arceus Type Chart](Legends-Arceus-Type-Chart) is also separate. Its combined damage rules differ: two weaknesses produce 2.5 times damage and two resistances produce 0.4 times damage. Do not infer that game's combined result from Sword and Shield multiplication.

## Before You Start

Validate matching Base ExeFS for the selected game and a writable Output Root.

## How To Use It

1. Open **Advanced Editors > Type Chart**.
2. Select an attacking-type and defending-type cell.
3. Choose Immune, Not Very Effective, Normal, or Super Effective.
4. Stage, review, and apply the chart.

The stored values are `0` for immune, `2` for half damage, `4` for normal, and `8` for double damage.

## Example

Changing one attacking-type and defending-type cell from `4` to `8` makes that direction super effective. The reverse matchup is a different cell and stays unchanged unless you edit it too.

## Technical Model

The chart is directional: 18 attacking types multiplied by 18 defending types produces 324 independently stored cells. The visible labels map the selected row and column to one byte in the owned table. KM Editor preserves all bytes outside that table.

The editor displays types in this familiar order:

`Normal, Fire, Water, Electric, Grass, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock, Ghost, Dragon, Dark, Steel, Fairy`

The executable table instead stores them as `Normal, Fighting, Flying, Poison, Ground, Rock, Bug, Ghost, Steel, Fire, Water, Grass, Electric, Psychic, Ice, Dragon, Dark, Fairy`. The editor maps each displayed row and column to that game-order index before reading or writing the byte.

```mermaid
flowchart LR
    A["Attacking type"] --> C["One chart cell"]
    B["Defending type"] --> C
    C --> D["0, 2, 4, or 8"]
    D --> E["Damage multiplier interpretation"]
```

Both supported builds store the chart at `main.ro+0x00743600` with length `0x144`. Writing the chart preserves the executable build identity, the complete `main.text` and `main.data` segments, the `main.ro` segment size, and every `main.ro` byte outside those 324 cells.

Normal effectiveness is displayed as a blank cell in the compact grid even though the stored byte is `4`. That display choice does not mean the value is absent. Randomizer uses the same table and the same legal byte set, so manual and randomized charts are two writers for one owned payload.

## Output And Safety

Type Chart writes only the 324-byte chart in the executable's read-only data segment. It preserves all executable text, data, build identity, and bytes outside the chart. Other supported advanced features therefore remain intact.

Randomizer uses the same owned chart region when Type Chart randomization is selected. The last applied chart output wins.

## Common Problems Or Limits

- **The chart is still vanilla:** confirm the generated executable in Output Root is loading.
- **Staging is blocked:** the build is unsupported or the chart range is not recognized.
- **A prior randomized chart disappeared:** applying a manually staged chart replaces that same table.

Related: [[Randomizer]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
