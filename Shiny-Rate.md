# Shiny Rate

Shiny Rate is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It changes the global random shiny reroll behavior used by normal shiny checks.

The base ExeFS is not modified. KM Editor writes reviewed LayeredFS output after the rate is staged, reviewed, and applied.

## What It Changes

Sword and Shield start from the modern base odds of `1/4096`. The game can make those odds better by rolling more personality values before it gives up.

Shiny Rate changes that reroll count in `exefs/main`.

| Preset | Odds shown | Status |
| --- | ---: | --- |
| Gen 3 | `1/8192` | Shown but disabled |
| Default | `1/4096` | Restores vanilla reroll logic |
| Shiny Charm | `1/1366` | Fixed 3 rolls |
| Masuda | `1/683` | Fixed 6 rolls |
| Masuda + Shiny Charm | `1/512` | Fixed 8 rolls |
| Always Shiny | `1/1` | Forces random shiny checks to pass |
| Custom | `1/X` | User entered odds from `1/2` through `1/4096` |

Custom odds are converted to the closest supported reroll count. The current patch can make shiny odds more common than vanilla, but it cannot make them rarer than `1/4096`. That is why the Gen 3 `1/8192` preset is visible but disabled.

## Masuda Method

Masuda Method is the breeding bonus for parents from different real world language games. In vanilla Sword and Shield, it gives extra shiny PID rolls while generating Eggs.

In this editor, the Masuda preset writes the same effective fixed roll count as the vanilla Masuda path: 6 rolls, roughly `1/683`. Masuda plus Shiny Charm writes 8 rolls, roughly `1/512`.

This editor does not check whether the player actually owns the Shiny Charm or is breeding with Masuda parents. It changes the global random shiny check behavior to the selected odds.

## Editing Flow

```mermaid
flowchart LR
    A["Open Shiny Rate"] --> B["Choose preset or custom odds"]
    B --> C["Stage Shiny Rate"]
    C --> D["Review change plan"]
    D --> E["Apply LayeredFS output"]
```

Choose a preset button, or enter a custom denominator for `1/X`. The editor shows both odds and percent so the choice is readable before staging.

## Target File

Shiny Rate writes one output:

| Output | Purpose |
| --- | --- |
| `exefs/main` | Updates the shiny reroll compare and break branch in the NSO `main.text` segment. |

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying the edit. If the executable is unsupported, ambiguous, or does not match the selected game, the editor blocks staging instead of patching a guessed site.

## Reserved ExeFS Regions

Shiny Rate owns one tiny `main.text` control range per game in the supported Sword and Shield 1.3.2 executables:

| Game | Region | Offset | Length | Purpose |
| --- | --- | ---: | ---: | --- |
| Sword | Reroll loop control | `0x00D31488` | `0x08` | Compare and loop break branch. |
| Shield | Reroll loop control | `0x00D314B8` | `0x08` | Compare and loop break branch. |

The patcher verifies that only the owned bytes change. It preserves:

* The NSO build ID.
* The entire `main.ro` segment.
* The entire `main.data` segment.
* The `main.text` segment size.
* Every `main.text` byte outside the Shiny Rate reserved range.

That lets Shiny Rate share `exefs/main` with other supported Advanced Editors without deleting their hooks or payload.

## What It Does Not Change

Shiny Rate does not unlock shiny locked encounters. Gift, trade, static, trainer, raid, nest, and Dynamax Adventures shiny flags stay owned by their original data. If an encounter is random and not shiny locked, it uses the edited random shiny rate. If the game forces or blocks shiny behavior somewhere else, Shiny Rate does not override that separate rule.

## Restore Vanilla

Choose Default, stage, review, and apply. KM Editor restores the original shiny reroll logic in the Shiny Rate owned bytes.

This is a restore flow, not a broad cleanup tool. It does not delete unrelated generated `exefs/main` output and it does not uninstall other Advanced Editors.

## Relationship To Other ExeFS Editors

Shiny Rate is independent:

1. It does not require [[Bag Hook]].
2. It does not use Bag Hook slots.
3. It does not grant items or touch save data.
4. It can coexist with [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Type Chart]], [[Fashion Unlock]], [[Royal Candy]], and [[Dynamax Adventures]] because each editor owns separate reserved regions.
5. It can coexist with [[Gym Uniform Removal]], which writes a separate build-ID IPS32 patch.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If staging is blocked, check that the selected game matches the validated ExeFS and that the project is using a supported Sword or Shield 1.3.2 executable.

If the game still behaves like vanilla, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If a shiny locked encounter still cannot be shiny, that is expected. Shiny Rate changes random shiny odds, not lock flags.
