# Legends Arceus Outbreaks

Outbreaks edits supported regional outbreak settings, massive outbreak groups, second wave selection weights, duration choices, and linked encounter tables. Existing group membership and story progression remain intact.

## How To Use It

Configure a [PLA project with compression support](Legends-Arceus-Overview#project-setup), open Outbreaks, and choose the relevant tab. Inspect the selected region, group, or linked encounter table before Start Editing. Stage the complete changes, then Review and Apply.

## Settings And Selection

Regional settings include outbreak chances, Pokemon count ranges, and extra shiny rolls. Massive outbreak settings include location counts, rare group counts, and supported bonus chances. Counts must retain valid minimum/maximum relationships.

Group and second wave choices use relative weights. A selection must retain at least one positive weight. Weights of 1 and 3 mean a 1:3 relationship among those choices, not 1% and 3%.

Duration choices are stored in seconds, from 60 through 3,600, and must exceed the preserved warning time. These are massive outbreak duration choices. They do not expose distortion timing or a separate general outbreak delay.

## Follow The Consumers

```mermaid
flowchart LR
    A["Area outbreak selection"] --> B["Existing group"]
    B --> C["First wave encounter table"]
    B --> D["Second wave selection"]
    D --> E["Second wave encounter table"]
```

The editor follows links inside the owning area. Shared tables affect every linked consumer. If the same encounter field is staged from another supported PLA editor, the later value replaces its earlier pending value. Different fields combine before complete record validation.

For example, changing a shared group's encounter species is not limited to the one tab from which it was opened. Inspect related records before applying a broad change.

## Files And Limits

Loose outbreak resources under `bin/field/encount/` compose with encounter members in `bin/archive/field/resident_release.gfpak`. Archive edits share the same preservation and 64 MiB limit as [Wild Encounters](Legends-Arceus-Wild-Encounters).

Story conditions, first and second wave links, group membership, warning data, placements, and empty selection identities remain fixed. Unsupported species, profiles, and inherited level combinations stay protected. Tables, slots, and groups cannot be added, removed, or reordered.

Shiny bonus rolls affect the relevant encounter rule, not base shiny odds or shiny locks. Research and charm bonuses have separate [Gameplay Rules](Legends-Arceus-Weather-And-Gameplay-Rules#gameplay-rules) controls.
