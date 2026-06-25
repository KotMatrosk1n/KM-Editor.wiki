# Wild Encounters Editor

This Legends Z-A page covers wild encounter Pokemon rows loaded through Z-A spawner and encounter data.

Z-A wild encounters are not organized like Sword and Shield weather tables or Scarlet and Violet condition rows. The editor shows the Z-A table and slot structure that KM Editor can resolve.

## What It Shows

* Encounter table list with location and source context.
* Selected table provenance.
* Slot cards with species, form, level range, and probability.
* Linked encounter data when the referenced row can be resolved.
* Diagnostics for unresolved encounter references.

```mermaid
flowchart LR
    A["Spawner table"] --> B["Encounter slots"]
    B --> C["Encounter data row"]
    C --> D["Species and form"]
    C --> E["Level range"]
    C --> F["Probability"]
```

## What You Can Edit

* Slot species.
* Slot form.
* Minimum level.
* Maximum level.

Species choices are filtered to Pokemon marked present in Z-A Pokemon Data.

## Probability

Probability is shown for review. Current editing focuses on the mapped Pokemon and level fields for existing rows.

## When To Use This

* Editing existing Z-A wild Pokemon slots.
* Reviewing unresolved source references.
* Checking source provenance for spawner driven encounter data.

## Notes

Unresolved encounter data means KM Editor found a reference that did not resolve to a loaded encounter row. It reports that state instead of pretending the row is safe to edit.
