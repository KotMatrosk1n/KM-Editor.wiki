# Scarlet And Violet Tera Raids Editor

The Tera Raids Editor covers existing raid rows for Paldea, Kitakami, Blueberry, and event data, together with their fixed and lottery reward tables.

## Raid Pokemon And Rules

Mapped raid fields include:

* Game version, difficulty, delivery group, spawn rate, capture rate, and capture level.
* Species, form, level, held item, ball, ability, nature, gender, shiny setting, and Tera type.
* Move selection mode and four move slots.
* IVs, flawless IV count, scale, height, and weight values.
* HP multiplier, shield thresholds, and double action behavior.

Source and layer labels identify whether a row comes from base data or existing loose output.

## Rewards

The selected raid shows its fixed reward and lottery reward links. Mapped reward rows expose item, amount, rate, category, and rare settings where those fields exist.

Reward tables can be shared by more than one raid. Check the table key and source information before editing a reward, because changing a shared row affects every raid that points to it.

## Move Handling

Default move rows are resolved for display. When a mapped raid move is changed, KM Editor writes a complete consistent move set rather than discarding the other visible slots.

## Save Behavior

Saving stages raid and reward changes in [[Changes and Apply]]. The output plan lists every target file, which is especially important when one edit touches both a raid row and a linked reward table.

The editor changes existing mapped rows. Adding or removing raid records is not supported. Event scheduling, delivery, and scripts outside the mapped data can still affect whether a custom raid appears.
