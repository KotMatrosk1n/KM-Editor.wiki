# Tera Raids Editor

This Scarlet and Violet page covers Tera raid Pokemon, stars, Tera types, boss settings, fixed rewards, lottery rewards, and source provenance.

It is separate from [[Raid Battles Editor]] because Scarlet and Violet raids use their own data layout and reward tables. Sword and Shield raid editors are not reused by this page.

## What It Shows

* Tera raid list with region, star rating, species, Tera type, version, and source layer.
* Selected raid Pokemon details.
* Fixed reward and lottery reward table summaries.
* Reward table rows with item, count, rate, category, and rare flag details where mapped.
* Source file and layer provenance for raids and reward tables.

```mermaid
flowchart LR
    A["Tera raid"] --> B["Pokemon setup"]
    A --> C["Stars and version"]
    A --> D["Boss behavior"]
    A --> E["Fixed rewards"]
    A --> F["Lottery rewards"]
```

## What You Can Edit

* Raid version, difficulty, delivery group, spawn rate, capture rate, and capture level.
* Species, form, level, held item, ball item, ability, nature, gender, shiny behavior, and Tera type.
* Move mode and move slots.
* IVs, flawless IV count, scale, height, and weight fields.
* Boss behavior fields such as HP multiplier, shield trigger values, double action values, and reward table links.
* Fixed and lottery reward table rows where the selected reward table supports mapped fields.

## Reward Tables

Fixed rewards and lottery rewards are shown beside the selected raid because changing a raid boss without seeing its reward links is how you end up wondering why the prize pool ignored your careful plan.

Reward rows still save as normal staged edits. KM Editor keeps the reward source provenance visible so shared reward tables are easier to spot before apply.

## Save Behavior

Saving Tera raid edits stages only the changed fields into the active session. Review and apply happen through [[Changes and Apply]].

The editor uses the Scarlet and Violet data cache when cache support is enabled for the project. That matters because raids touch raid rows, reward tables, item labels, move labels, Pokemon labels, and ability labels.

## When To Use This

* Editing Scarlet and Violet raid Pokemon without using Sword and Shield raid assumptions.
* Adjusting star ratings, Tera types, boss settings, and reward tables together.
* Reviewing reward table provenance before changing drops.
* Keeping raid edits in the same pending change session as other Scarlet and Violet editor changes.

## Notes

Add and remove raid rows are still future work. The current editor focuses on editing existing mapped raid and reward rows.

Some raw source values remain visible because they are part of the raid data, not interface text.
