# Randomizer

Randomizer is a Tools workflow for Pokemon Sword and Pokemon Shield projects. It creates deterministic randomized output across Pokemon data, encounters, raid rewards, and the type chart, then gives you a shareable `KM1` seed for the exact generated result.

The base RomFS and ExeFS files are not modified. KM Editor writes reviewed LayeredFS output after the Randomize or Apply Randomization Seed flow is confirmed.

## What It Can Randomize

Randomizer is split into focused sections so users can choose only the parts they want:

| Section | Examples |
| --- | --- |
| Pokemon | Abilities, evolutions, held items, catch rates, stats, types, move compatibility, learnsets, and expanded learnsets. |
| Encounters | Wild encounters, static encounters, and gift Pokemon. |
| Raids | Raid rewards and raid bonus rewards. |
| Battle mechanics | Type chart effectiveness values. |

Pokemon options expose their child settings only when the parent option is enabled. For example, enabling Pokemon learnsets reveals learnset-specific controls such as STAB-first moves, fixed-damage move filtering, required damaging moves, and expanding learnsets to 25 moves.

## Protected Pokemon

Randomizer does not randomize Zacian, Zamazenta, or Eternatus entries.

Those species are protected as source rows and replacement targets across Pokemon data, wild encounters, static encounters, gift Pokemon, and evolution targets. Their alternate forms are protected too because the species id is the thing that matters here.

If one of those Pokemon appears in the loaded data, KM Editor leaves that entry alone instead of trying to be clever with a box legendary. It also keeps those species out of the replacement pool for other randomized entries.

## Seed Behavior

The seed represents the generated output, not just the checked options.

```mermaid
flowchart LR
    A["Select options"] --> B["Randomize"]
    B --> C["Generate output"]
    C --> D["Create KM1 seed for that output"]
    D --> E["Share seed"]
    E --> F["Apply Randomization Seed"]
    F --> G["Recreate the same output"]
```

Each press of Randomize creates a new result and therefore a new seed. If a user randomizes Pokemon learnsets and static encounters three times, those three runs should produce three different seeds because the generated learnsets and encounters are different.

Applying a shared seed does not require pressing Randomize afterward. After confirmation, KM Editor applies the seed output directly and writes the same generated result that the original user shared.

## Seed Integrity

Shared seeds are not treated as trusted text. KM Editor checks that a seed:

- Uses a supported `KM1` format, or a legacy supported Randomizer seed format.
- Passes checksum validation.
- Decodes into supported Randomizer output domains.
- Matches the expected output hash for the currently loaded project before writing files.

If the seed is random text, damaged, from an unsupported format, or does not match the current project state, KM Editor blocks the apply instead of guessing.

## Wild Encounters

Wild encounter randomization uses the Encounters workflow underneath. It is Sword and Shield aware:

- Sword reads the Sword symbol and hidden encounter archives.
- Shield reads the Shield symbol and hidden encounter archives.
- Mixed or unset game selection can expose both sets during inspection.

Wild encounters fill all applicable slots for normal grass, fishing, shaking trees, and weather-specific tables when those tables exist. Hidden and symbol encounters mirror the same safety rules, but KM Editor does not invent sub-tables that a zone does not have.

Encounter odds are regenerated so the active slots add up to exactly 100 percent. Slot order is descending by chance, so slot 1 is the highest chance, slot 2 is lower than slot 1, and so on.

## Raid Rewards And Royal Candy

Raid reward randomization is Royal Candy aware. If Royal Candy is installed, Randomizer avoids adding item `1128` to raid reward and raid bonus reward lists.

This keeps Royal Candy ownership separate from ordinary item reward generation and avoids putting the reserved item into reward tables that should not own it.

## Type Chart

Type chart randomization uses the [[Type Chart]] workflow underneath and writes `exefs/main` through the same reserved `main.ro` table range.

It has two optional immunity modes:

- No immunities: removes vanilla immunities from the randomized output and prevents new immunities from being rolled.
- No more than one immunity per attacking type: lets each attacking type roll at most one immune matchup.

Those two options are mutually exclusive. If both are present in an imported seed, KM Editor normalizes the seed to the supported single active mode before generating output.

## Restore Vanilla Values

Restore Vanilla Values removes Randomizer output tracked by Randomizer's manifest. It deletes only generated `romfs/` or `exefs/` files that the Randomizer wrote and tracked.

It is not a broad output-folder cleanup tool. Unrelated LayeredFS files, manual edits, and other editor output are left alone.

## Progress And Diagnostics

Randomize and Apply Randomization Seed can touch a lot of files. KM Editor shows a progress screen while the operation runs, then shows:

- The generated seed.
- A copy button for the seed.
- Save results with written file counts.
- Diagnostics for warnings or blocked output.

Long save-result and Randomizer diagnostic lists scroll after roughly five visible entries.

## Best Practices

1. Validate the project paths first.
2. Choose a small set of randomizer options for the kind of run you want.
3. Press Randomize, review the warnings, and copy the seed.
4. Keep the seed with your mod notes if you want the result to be reproducible later.
5. Use Apply Randomization Seed when matching another user's output exactly matters.

If a seed fails to apply, check that the same base game, update data, output state, and required companion mods are present.
