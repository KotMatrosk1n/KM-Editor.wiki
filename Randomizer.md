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

## Important Behavior

- Options can cover Pokemon data, learnsets, compatibility, wild encounters, static and gift encounters, raid rewards, and Type Chart.
- Zacian, Zamazenta, Eternatus, and their forms are protected as source rows and replacement targets.
- Encounter slots and probabilities are regenerated only for tables that exist in the selected game, with active weights totaling 100.
- If Royal Candy is installed, its reserved item is excluded from randomized raid rewards.
- Type Chart immunity options are mutually exclusive and use the same owned table as [[Type Chart]].

The generated seed represents the output, not only the checked boxes. Randomizing again creates a different result and seed.

## Output And Safety

Seed format, checksum, supported domains, and expected output hash are validated before writing. Base files are never modified.

**Restore Vanilla Values** removes only files tracked by Randomizer's manifest. It is not a general Output Root cleanup tool.

## Common Problems Or Limits

- **A seed is rejected:** confirm it is complete and that the base game, update data, and relevant output state match.
- **A protected Pokemon did not change:** expected.
- **A condition table was not randomized:** that table does not exist for the selected game or location.
- **A manual Type Chart disappeared:** Randomizer and Type Chart own the same chart output; the last applied result wins.

Related: [[Wild Encounters Editor]], [[Type Chart]], [[Game Dump]], [[Sword and Shield Troubleshooting]]
