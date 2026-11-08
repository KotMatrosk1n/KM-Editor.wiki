# Randomizer

Randomizer creates repeatable Sword and Shield output for the Pokemon, trainer, encounter, item, shop, and Type Chart options you select. Save the generated `KM2` seed to reproduce the result with the same game, update data, and relevant starting output.

## Before You Start

Validate the correct game, update data, and Output Root. Keep a separate backup of any existing mod output you may want to restore.

## How To Use It

1. Open **Tools > Randomizer**.
2. Enable only the categories and options you want.
3. Enter an optional user seed, then choose **Randomize**.
4. Review diagnostics and copy the generated `KM2` seed.

To reproduce another result, import the seed and choose **Apply Randomization Seed**. This also accepts existing `KM1` and `KMR1` seeds.

## Example

Enable wild encounters and learnsets, generate a result, and copy its `KM2` seed. Use **Apply Randomization Seed** to replay that result. Use **Randomize** to roll a new result.

## Important Behavior

- Zacian, Zamazenta, Eternatus, and their forms are protected as source rows and replacement targets.
- Installed and enabled restorations can enter compatible replacement pools. Battle transformation forms are excluded.
- Encounter slots and probabilities are regenerated only for tables that exist in the selected game, with active weights totaling 100.
- Item pools exclude protected key and system items, including the reserved Royal Candy item when installed.
- Type Chart immunity options are mutually exclusive and use the same owned table as [[Type Chart]].

The generated seed represents the output, not only the checked boxes. Randomizing again creates a different result and seed.

## Deterministic Pipeline

```mermaid
flowchart LR
    A["Validated game and current output state"] --> D["Deterministic randomization"]
    B["Enabled domains and options"] --> D
    C["User seed or imported release seed"] --> D
    D --> E["Planned domain changes"]
    E --> F["Output hash and shareable seed"]
```

The starting data is part of reproducibility. A seed can be valid text and still be incompatible with a different game, update, or relevant output state.

## Domain Model

| Domain | Examples of supported controls |
| --- | --- |
| Pokemon | Abilities, evolutions, held items, catch rate, stats, types, compatibility, and learnsets. Learnset options include matching the first move to a Pokemon type, requiring damaging moves, filtering fixed damage, and expanding to 25 moves from level 1 through 75. |
| Trainers | Species, legendary eligibility, level scaling, full boss teams, abilities, moves, held items, natures, gender, IVs, and EVs. |
| Encounters | Existing wild Symbol and Hidden tables, static encounters, and gift Pokemon. |
| Items and shops | Shop inventory, visible and hidden pickups, shaking tree items, and regular and bonus raid rewards. |
| Type Chart | Matchups plus either no immunities or at most one immunity per attacking type. |

Child options matter only when their parent domain is enabled. For example, expanding learnsets does not create output unless learnset randomization is active. The two Type Chart immunity modes are mutually exclusive because they define incompatible constraints over the same generated cells.

Wild generation follows the selected game's existing table graph. It fills applicable active slots, regenerates their weights to total exactly 100, and orders the generated slots from highest to lowest chance. It does not invent a weather, fishing, tree, Symbol, or Hidden subtable that the selected location does not store.

Trainer level scaling ranges from 25 to 1000 percent, with resulting levels limited to 1 through 100. Full boss teams keep the ace last. Shop and pickup randomization changes eligible items while preserving their prices and conditions where applicable.

## Seed Integrity

A `KM2` seed contains normalized settings and an output hash. Import checks its format, checksum, supported options, and expected output hash before writing. The hash binds the seed to the result. Import rejects starting data that would produce a different result. Older seed versions replay using the options and behavior they encode.

## Output And Safety

Seed format, checksum, supported domains, and expected output hash are validated before writing. Base files are never modified.

**Restore Vanilla Values** restores values still owned by Randomizer and preserves later edits. If a randomized shop item has since been edited by hand, that later value is preserved.

## Common Problems Or Limits

- **A seed is rejected:** confirm it is complete and that the base game, update data, and relevant output state match.
- **A protected Pokemon did not change:** expected.
- **A condition table was not randomized:** that table does not exist for the selected game or location.
- **A manual Type Chart disappeared:** Randomizer and Type Chart own the same chart output; the last applied result wins.

Related: [[Wild Encounters Editor]], [[Type Chart]], [[Game Dump]], [[Sword and Shield Troubleshooting]]
