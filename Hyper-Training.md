# Hyper Training

Hyper Training is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It changes the Battle Tower Hyper Training NPC so the required Pokemon level can be something other than Lv.100.

The base RomFS and ExeFS files are not modified. KM Editor writes reviewed LayeredFS output after the change plan is staged, reviewed, and applied.

## What It Changes

The vanilla NPC requires a Pokemon to be Lv.100 before Bottle Caps or Gold Bottle Caps can be used. Hyper Training lets you choose a new minimum level from Lv.1 through Lv.100.

```mermaid
flowchart LR
    A["Chosen cutoff"] --> B["Hyper Training AMX script"]
    A --> C["English NPC dialogue"]
    A --> D["exefs/main picker checks"]
    B --> E["NPC accepts Pokemon at or above cutoff"]
    C --> F["Dialogue mentions the selected level"]
    D --> G["Runtime checks use the same cutoff"]
```

- Lv.100 restores the vanilla cutoff.
- Lv.1 through Lv.99 install a custom cutoff.
- The editor clamps the UI input to the supported 1-100 range before staging.
- Bottle Cap and Gold Bottle Cap behavior stays otherwise vanilla.

## Target Files

Hyper Training can write three outputs:

| Output | Purpose |
| --- | --- |
| `romfs/bin/script/amx/hyper_training.amx` | Changes the NPC script minimum level comparison. |
| `romfs/bin/message/English/script/sub_event_007.dat` | Updates the English Hyper Training dialogue lines that mention the level requirement. |
| `exefs/main` | Changes the simple runtime picker cutoff checks to the selected level. |

The dialogue update is English only. Other languages are not rewritten by this editor.

## Sword And Shield Support

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying runtime output.

Sword and Shield use the same Hyper Training behavior, but the runtime check sites sit at different offsets. KM Editor chooses the Sword or Shield layout from the detected build ID and blocks mixed-game projects instead of patching the wrong executable.

Shield uses the same layout shape as Sword with the established `+0x30` executable offset shift.

## Runtime Patch Scope

Hyper Training edits only the simple cutoff checks needed for the NPC and picker logic. It intentionally does not own broad visual state, remaining-level, or box sprite tint paths.

That means a Pokemon at or above the custom cutoff can be accepted by Hyper Training, even if the vanilla party or box picker still visually tints non-Lv.100 Pokemon in some views. Annoying, yes. Safer than pretending the tint path was solved when it was not.

## Reserved ExeFS Regions

Hyper Training owns these `main.text` regions:

| Game | Region | Offset | Length | Purpose |
| --- | --- | ---: | ---: | --- |
| Sword | Preflight compare | `0x00F98F18` | `0x04` | Early picker level compare. |
| Sword | Eligibility check | `0x00F9A314` | `0x08` | Eligible-slot compare and branch. |
| Sword | Gray-out check | `0x00F9A334` | `0x08` | Existing picker gray-out compare and branch used by the simple cutoff path. |
| Sword | Detail check | `0x00F9E4C0` | `0x08` | Selected Pokemon detail compare and branch. |
| Shield | Preflight compare | `0x00F98F48` | `0x04` | Early picker level compare. |
| Shield | Eligibility check | `0x00F9A344` | `0x08` | Eligible-slot compare and branch. |
| Shield | Gray-out check | `0x00F9A364` | `0x08` | Existing picker gray-out compare and branch used by the simple cutoff path. |
| Shield | Detail check | `0x00F9E4F0` | `0x08` | Selected Pokemon detail compare and branch. |

These ranges are separate from [[Catch Cap Editor]], [[IV Screen]], and [[Royal Candy]] ranges. Hyper Training can share the generated `exefs/main` file with those editors, but it must not share byte ranges with them.

## Install Flow

The normal flow is:

1. Open Advanced Editors.
2. Open Hyper Training.
3. Choose a minimum level from Lv.1 to Lv.100.
4. Stage the cutoff.
5. Review the change plan.
6. Apply.

During apply, KM Editor reads the current layered `exefs/main` when one exists. That lets Hyper Training preserve other installed ExeFS editors and rewrite only its reserved bytes.

## Restore Vanilla

Set the cutoff back to Lv.100, stage, review, and apply. KM Editor restores the Hyper Training script/runtime level checks to the vanilla cutoff.

This is a restore flow, not a broad cleanup tool. It does not delete unrelated layered files and it does not uninstall other Advanced Editors.

## Relationship To Other Hook Editors

Hyper Training is independent:

1. It does not require [[Bag Hook]].
2. It does not use Bag Hook slots.
3. It does not grant items or touch save data.
4. It can coexist with [[Catch Cap Editor]], [[IV Screen]], and [[Royal Candy]] in the same generated `exefs/main` because each editor owns separate reserved regions.
5. It can coexist with [[Gym Uniform Removal]], which writes a separate build-ID IPS32 patch.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If the NPC still says Lv.100, check that the LayeredFS output root contains the generated `hyper_training.amx` and English `sub_event_007.dat` from the latest apply.

If the runtime behavior still acts like Lv.100, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If staging is blocked, the selected project game may not match the base ExeFS build ID, or the Hyper Training runtime bytes may not match vanilla or KM-owned output. KM Editor blocks ambiguous executable states rather than guessing.

If the party or box UI still tints non-Lv.100 Pokemon, that is the current visual limitation. The functional cutoff is the supported part of this editor.
