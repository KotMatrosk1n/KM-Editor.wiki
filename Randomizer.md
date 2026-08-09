# Randomizer

Randomizer creates deterministic Sword and Shield output for selected Pokemon, encounter, raid-reward, and type-chart domains. A result can be reproduced from its shareable `KM1` seed when the validated game, update data, and relevant output state match.

## Before You Start

Validate the correct game, update data, and Output Root. Keep a separate backup of any existing mod output you may want to restore.

## How To Use It

1. Open **Tools > Randomizer**.
2. Enable only the categories and options you want.
3. Enter an optional user seed, then choose **Randomize**.
4. Review diagnostics and copy the generated `KM1` seed.

To reproduce another result, import the seed and choose **Apply Randomization Seed**. Do not randomize again afterward.

## Example

Enable wild encounters and learnsets, generate a result, and copy its `KM1` seed. Applying that seed later against the same validated game, update data, and relevant starting output reproduces the encoded result. Pressing **Randomize** again creates a new result rather than replaying the saved one.

## Important Behavior

- Options can cover Pokemon data, learnsets, compatibility, wild encounters, static and gift encounters, raid rewards, and Type Chart.
- Zacian, Zamazenta, Eternatus, and their forms are protected as source rows and replacement targets.
- Encounter slots and probabilities are regenerated only for tables that exist in the selected game, with active weights totaling 100.
- If Royal Candy is installed, its reserved item is excluded from randomized raid rewards.
- Type Chart immunity options are mutually exclusive and use the same owned table as [[Type Chart]].

The generated seed represents the output, not only the checked boxes. Randomizing again creates a different result and seed.

## Deterministic Pipeline

```mermaid
flowchart LR
    A["Validated game and current output state"] --> D["Deterministic randomization"]
    B["Enabled domains and options"] --> D
    C["User seed or imported KM1 seed"] --> D
    D --> E["Planned domain changes"]
    E --> F["Output hash and shareable KM1 seed"]
```

The starting data is part of reproducibility. A seed can be valid text and still be incompatible with a different game, update, or relevant output state.

## Domain Model

| Domain | Examples of supported controls |
| --- | --- |
| Pokemon data | Abilities, evolutions, held items, catch rate, stats, types, compatibility, and learnsets. |
| Learnsets | Same-type first move, required damaging moves, fixed-damage filtering, and expansion to 25 moves from level 1 through 75. |
| Encounters | Existing wild Symbol and Hidden tables, static encounters, and gift Pokemon. |
| Raid economy | Regular and bonus reward tables, with the reserved Royal Candy item excluded when that feature is installed. |
| Battle mechanics | Type Chart values plus either no immunities or at most one immunity per attacking type. |

Child options matter only when their parent domain is enabled. For example, expanding learnsets does not create output unless learnset randomization is active. The two Type Chart immunity modes are mutually exclusive because they define incompatible constraints over the same generated cells.

Wild generation follows the selected game's existing table graph. It fills applicable active slots, regenerates their weights to total exactly 100, and orders the generated slots from highest to lowest chance. It does not invent a weather, fishing, tree, Symbol, or Hidden subtable that the selected location does not store.

## KM1 Seed Integrity

A `KM1` seed contains normalized configuration plus the generated-output identity. Import checks the prefix and alphabet, checksum, supported domains, normalized option relationships, and expected output hash before writing.

The output hash is why a seed is more than a reusable checkbox preset. It binds the result to the generated domain plan. If current base data or relevant layered input would produce different bytes, the imported seed is rejected rather than silently creating a similar but non-identical randomization.

## Output And Safety

Seed format, checksum, supported domains, and expected output hash are validated before writing. Base files are never modified.

**Restore Vanilla Values** removes only files tracked by Randomizer's manifest. It is not a general Output Root cleanup tool.

## Common Problems Or Limits

- **A seed is rejected:** confirm it is complete and that the base game, update data, and relevant output state match.
- **A protected Pokemon did not change:** expected.
- **A condition table was not randomized:** that table does not exist for the selected game or location.
- **A manual Type Chart disappeared:** Randomizer and Type Chart own the same chart output; the last applied result wins.

Related: [[Wild Encounters Editor]], [[Type Chart]], [[Game Dump]], [[Sword and Shield Troubleshooting]]
