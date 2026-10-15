# Titan Swapper

Titan Swapper chooses the Pokemon fought in each supported Scarlet or Violet Titan phase while keeping the original Titan in story scenes. It is a **Beta Editor** for game version 4.0.0. Enable Beta Editors after validating your project, then open Titan Swapper.

Complete encounters still need game verification, including cameras, actor size, water movement, defeat and retry, progression, and cleanup. Supported native Gameplay Options and TM material visibility transformations can share the compiled script. Separately installed packages must be refreshed and upgraded after standalone changes.

## How To Use It

1. Select a Titan and phase from the list.
2. Start editing and enable **Use replacement in this phase**.
3. Choose an available species and a level from 1 through 100. Replacements use the base form, normal ability selection and level up moves.
4. Review the separate **Story scenes** and **In battle** cards.
5. Stage the change, review the output and apply it through [Changes and Apply](Changes-and-Apply).

Each phase is independent. Disabling its replacement restores the original battle for that phase. Original Titan stat adjustments still apply, so the entered species and level are not a promise of ordinary wild Pokemon stats.

## Supported Battles

| Titan | Edition | Editable phases |
| --- | --- | --- |
| Klawf | Both | First battle and battle with Arven |
| Bombirdier | Both | First battle and battle with Arven |
| Orthworm | Both | First battle and battle with Arven |
| Great Tusk | Scarlet | First battle and battle with Arven |
| Iron Treads | Violet | First battle and battle with Arven |
| Dondozo | Both | First battle and battle with Arven |
| Tatsugiri | Both | Final battle |

Each edition has eleven phases. Decoys and later catchable encounters are outside this editor.

## Story And Combat Identity

```mermaid
flowchart LR
    A["Original Titan event"] --> B["Original story actor and scene animations"]
    A --> C{"Replacement enabled for this phase?"}
    C -->|No| D["Original battle identity"]
    C -->|Yes| E["Separate temporary combat actor"]
    E --> F["Chosen base species and level"]
```

For example, replacing Klawf's first battle with Eevee at level 16 leaves Klawf assigned to its story scenes. The later battle with Arven still uses its own setting. This separation avoids asking Eevee to play Klawf's original scene animations, but does not establish that every replacement works in every complete encounter.

The species list is restricted to present base forms with a supported model resource. Alternate forms and arbitrary model assemblies are not authored here.

## Stored Data And Output

The event table is `world/data/battle/eventBattlePokemon/eventBattlePokemon_array.bin`. Original story rows remain intact. Enabled replacements add owned `km_titan_` rows, and the supported compiled `main.blua` routes the selected battle phases to those rows. The output includes the required standalone descriptor for the selected layout. This feature writes RomFS data and has no ExeFS patch.

The writer accepts exact supported script layouts and known compatible transformations. Unrecognized script edits are blocked instead of being overwritten. TM material visibility and native Gameplay Options use verified independent script regions and helpers, allowing supported contributions to compose without replacing the other feature.

## Arven's Partner Teams

The five Titan partner teams are edited in [Scarlet and Violet Trainers](Scarlet-and-Violet-Trainers-Editor). Supported base form lead changes also update their named scene actors. These teams cannot enable Terastallization because doing so can stop the encounter from progressing. Existing enabled data has an explicit disable action. Other Arven battles and other partner teams retain their own rules.

## Older Output And Recovery

The next reviewed Scarlet or Violet editor output can repair eligible unchanged KM owned Titan and partner output from older versions, even when the requested edit is in another editor. It separates old battle replacements from story identities, synchronizes the five partners and clears their legacy Terastallization settings.

Current staged choices take priority. Externally modified or unowned files are not silently repaired, and clean base files remain untouched. A recorded recovery prevents later intentional choices from being repeatedly replaced. Inspect the combined output plan when opening an older project.

Titan Swapper's Beta phase settings are not exposed through editable YAML. The separate trainer partner restrictions still apply to trainer YAML imports.

Related: [Scarlet and Violet Overview](Scarlet-and-Violet-Overview), [Output Safety and Recovery](Output-Safety-And-Recovery), [Gameplay Settings](Gameplay-Settings).
