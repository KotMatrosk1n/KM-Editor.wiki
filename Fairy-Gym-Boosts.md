# Fairy Gym Boosts

Fairy Gym Boosts is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It edits the stat changes attached to Fairy Gym quiz answers during the Ballonlea gym challenge and Opal battle.

The base RomFS is not modified. KM Editor writes reviewed LayeredFS output after the change is staged, reviewed, and applied.

## What It Changes

The Fairy Gym asks questions during the challenge and during Opal's battle. Each answer can apply a stat outcome when the answer is right or wrong.

KM Editor maps the known answer commands to these trainers:

* Annette 113.
* Teresa 114.
* Theodora 115.
* Opal 108.

Each mapped answer can stage supported changes for:

* Atk.
* Def.
* Sp.Atk.
* Sp.Def.
* Speed.

Each stat can be set from `+6` through `-6`, or left at `0` for no boost or drop. The game stores one outcome per answer side, so the editor exposes right answer and wrong answer choices separately.

## Editing Flow

```mermaid
flowchart LR
    A["Open Fairy Gym Boosts"] --> B["Choose trainer"]
    B --> C["Choose answer outcome"]
    C --> D["Set stat stages"]
    D --> E["Stage Fairy Gym Boosts"]
    E --> F["Review change plan"]
    F --> G["Apply LayeredFS output"]
```

Open the editor, choose Annette, Teresa, Theodora, or Opal, then update the listed answer outcomes. If a stat is left unselected, KM Editor treats it as `0`.

## Target Files

Fairy Gym Boosts writes the BSEQ files that contain the mapped quiz answer commands. It does not edit the save file and it does not patch `exefs/main`.

KM Editor stages only the answer command slots it recognizes. If the loaded script bytes do not match a known Fairy Gym quiz command, staging is blocked instead of guessing.

## Restore Vanilla

Use Restore to Vanilla to stage the original Fairy Gym quiz outcomes. This uses KM Editor's known vanilla answer outcomes, not whatever modified values are currently loaded from the output folder.

Restore to Vanilla does not delete unrelated script edits. It writes the mapped Fairy Gym answer command slots back to vanilla values through the normal review and apply flow.

## Relationship To Other Advanced Editors

Fairy Gym Boosts is independent:

* It does not require [[Bag Hook]].
* It does not use Bag Hook slots.
* It does not edit inventory or save data.
* It does not write `exefs/main`.
* It can be used alongside [[Type Chart]], [[Fashion Unlock]], [[Gym Uniform Removal]], [[Royal Candy]], and the other Advanced Editors because it owns different script output.

## Troubleshooting

If a quiz answer still behaves like vanilla, make sure the output root contains the generated Fairy Gym script output and that your mod loader is loading that output.

If staging is blocked, the selected project may have unknown Fairy Gym script edits in the same command slots. Remove or repair the conflicting output, then stage the Fairy Gym Boosts changes again.
