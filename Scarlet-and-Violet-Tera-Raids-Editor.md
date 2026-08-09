# Scarlet And Violet Tera Raids Editor

The Tera Raids Editor covers existing raid rows for Paldea, Kitakami, Blueberry, and event data, together with their fixed and lottery reward tables.

Select the correct regional or event row, edit its mapped Pokemon or battle values, then inspect its linked reward keys before staging. A raid and its rewards are related through references; they are not one flat record.

```mermaid
flowchart LR
    A["Raid row"] --> B["Pokemon and battle rules"]
    A --> C["Fixed reward key"]
    A --> D["Lottery reward key"]
    C --> E["Shared fixed reward table"]
    D --> F["Shared lottery reward table"]
    E --> G["Every raid that references this key"]
    F --> G
```

## Raid Pokemon And Rules

Mapped raid fields include:

- Game version, difficulty, delivery group, spawn rate, capture rate, and capture level.
- Species, form, level, held item, ball, ability, nature, gender, shiny setting, and Tera type.
- Move selection mode and four move slots.
- IVs, flawless IV count, scale, height, and weight values.
- HP multiplier, shield thresholds, double-action behavior, and fixed or lottery reward-table links.

Source and layer labels identify whether a row comes from base data or existing loose output.

## Rewards

The selected raid shows editable fixed reward and lottery reward links. Fixed reward rows expose category, recipient, item, and amount. Lottery reward rows expose category, item, amount, rate, and the rare-item flag.

Fixed reward recipients are constrained to the mapped choices: all players, host, guest, or once. Reward categories distinguish ordinary items, Pokemon materials, and Tera shards so the item value is interpreted in the correct domain.

Reward tables can be shared by more than one raid. Check the table key and source information before editing a reward, because changing a shared row affects every raid that points to it.

For example, changing one item amount in fixed reward key `R` changes that row once. Every raid that references `R` reads the new amount; KM Editor does not clone a private reward table for only the selected raid.

## Move Handling

Default move rows are resolved for display. When a mapped raid move is changed, KM Editor writes a complete consistent move set rather than discarding the other visible slots.

If the resolved default set displays A, B, C, and D and you replace only A, the written manual set carries the replacement together with B, C, and D. This makes the transition from default selection to explicit moves visible and complete.

## Stage Behavior

Staging adds raid and reward changes in [[Changes and Apply]]. The output plan lists every target file, which is especially important when one edit touches both a raid row and a linked reward table.

The editor changes existing mapped rows. Adding or removing raid records is not supported. Event scheduling, delivery, and scripts outside the mapped data can still affect whether a custom raid appears.
