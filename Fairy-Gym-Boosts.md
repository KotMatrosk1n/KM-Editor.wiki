# Fairy Gym Boosts

Fairy Gym Boosts is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It edits the stat outcome presets attached to Fairy Gym quiz answer choices during the Ballonlea gym challenge and Opal battle.

The base RomFS is not modified. KM Editor writes reviewed LayeredFS output after the change is staged, reviewed, and applied.

## What It Changes

The Fairy Gym asks quiz questions during trainer battles and during Opal's battle. Each mapped answer choice points at one of the game's known quiz outcome presets.

KM Editor does not create arbitrary stat payloads such as any single stat from `+6` through `-6`. The editor lets each mapped answer choose one supported outcome from the existing command shape:

| Outcome | Stats changed |
| --- | --- |
| No effect | No stat change |
| `+1 Atk + Sp.Atk` | Raises Attack and Sp. Atk by 1 stage |
| `-1 Atk + Sp.Atk` | Lowers Attack and Sp. Atk by 1 stage |
| `+2 Atk + Sp.Atk` | Raises Attack and Sp. Atk by 2 stages |
| `-2 Atk + Sp.Atk` | Lowers Attack and Sp. Atk by 2 stages |
| `+1 Def + Sp.Def` | Raises Defense and Sp. Def by 1 stage |
| `-1 Def + Sp.Def` | Lowers Defense and Sp. Def by 1 stage |
| `+2 Def + Sp.Def` | Raises Defense and Sp. Def by 2 stages |
| `-2 Def + Sp.Def` | Lowers Defense and Sp. Def by 2 stages |
| `+1 Speed` | Raises Speed by 1 stage |
| `-1 Speed` | Lowers Speed by 1 stage |
| `+2 Speed` | Raises Speed by 2 stages |
| `-2 Speed` | Lowers Speed by 2 stages |

The sign is separate from the preset. A mapped answer can be changed to a boost, a drop, or no effect as long as the selected preset is one of the supported outcomes above.

## Trainer Mapping

The editor groups the known answer choices by the trainer that owns the quiz moment:

| Trainer | Trainer id | Question | Answer choice | Vanilla role | Vanilla outcome |
| --- | ---: | --- | --- | --- | --- |
| Annette | `113` | Do you know about Fairy type's weaknesses? | Poison type | Right answer | `+1 Atk + Sp.Atk` |
| Annette | `113` | Do you know about Fairy type's weaknesses? | Steel type | Right answer | `+1 Atk + Sp.Atk` |
| Teresa | `114` | What was the previous Trainer's name? | Annetta | Wrong answer | `-1 Speed` |
| Teresa | `114` | What was the previous Trainer's name? | Annette | Right answer | `+1 Speed` |
| Theodora | `115` | What do I eat for breakfast every morning? | Curry | Wrong answer | `-1 Def + Sp.Def` |
| Theodora | `115` | What do I eat for breakfast every morning? | Omelets | Right answer | `+1 Def + Sp.Def` |
| Opal | `108` | Do you know my nickname? | The magic-user | Wrong answer | `-2 Speed` |
| Opal | `108` | Do you know my nickname? | The wizard | Right answer | `+2 Speed` |
| Opal | `108` | What is my favorite color? | Pink | Wrong answer | `-2 Def + Sp.Def` |
| Opal | `108` | What is my favorite color? | Purple | Right answer | `+2 Def + Sp.Def` |
| Opal | `108` | How old am I? | 16 years old | Right answer | `+2 Atk + Sp.Atk` |
| Opal | `108` | How old am I? | 88 years old | Wrong answer | `-2 Atk + Sp.Atk` |

The labels Right answer and Wrong answer describe the vanilla answer role. They do not lock the outcome. For example, a vanilla wrong answer can be changed to a boost, a drop, or no effect.

## Editing Flow

```mermaid
flowchart LR
    A["Open Fairy Gym Boosts"] --> B["Choose trainer"]
    B --> C["Choose answer choice"]
    C --> D["Pick supported outcome"]
    D --> E["Stage Fairy Gym Boosts"]
    E --> F["Review change plan"]
    F --> G["Apply LayeredFS output"]
```

Open the editor, choose Annette, Teresa, Theodora, or Opal, then change the Outcome dropdown for each mapped answer choice. Stage, review, and apply from inside the Fairy Gym Boosts panel.

## Target Files

Fairy Gym Boosts writes BSEQ battle sequence files:

| Source | Output |
| --- | --- |
| Annette quiz sequence | `romfs/bin/battle/waza/sequence/bk143.bseq` |
| Teresa quiz sequence | `romfs/bin/battle/waza/sequence/bk144.bseq` |
| Theodora quiz sequence | `romfs/bin/battle/waza/sequence/bk145.bseq` |
| Opal nickname quiz sequence | `romfs/bin/battle/waza/sequence/bk171.bseq` |
| Opal color quiz sequence | `romfs/bin/battle/waza/sequence/bk173.bseq` |
| Opal age quiz sequence | `romfs/bin/battle/waza/sequence/bk174.bseq` |

The editor does not edit the save file and it does not patch `exefs/main`.

KM Editor stages only the answer slots it recognizes. If a required BSEQ file is missing, staging is blocked. If a BSEQ payload is ambiguous or unsupported, KM Editor reports a diagnostic instead of guessing.

## Restore Vanilla

Use Restore to Vanilla to stage the original Fairy Gym quiz outcomes. This uses KM Editor's known vanilla answer outcomes, not whatever modified values are currently loaded from the output folder.

Restore to Vanilla does not delete unrelated script edits. It writes the mapped Fairy Gym answer slots back to vanilla values through the normal review and apply flow.

## Relationship To Other Advanced Editors

Fairy Gym Boosts is independent:

* It does not require [[Bag Hook]].
* It does not use Bag Hook slots.
* It does not edit inventory or save data.
* It does not write `exefs/main`.
* It can be used alongside [[Type Chart]], [[Fashion Unlock]], [[Gym Uniform Removal]], [[Royal Candy]], and the other Advanced Editors because it owns different BSEQ output.

## Troubleshooting

If a quiz answer still behaves like vanilla, make sure the output root contains the generated Fairy Gym BSEQ output and that your mod loader is loading that output.

If staging is blocked, the selected project may have unknown Fairy Gym script edits in the same answer slots. Remove or repair the conflicting output, then stage the Fairy Gym Boosts changes again.
