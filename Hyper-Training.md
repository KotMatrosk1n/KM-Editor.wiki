# Hyper Training

Hyper Training changes the minimum level required to use Hyper Training in Sword and Shield.

## Before You Start

Validate matching Sword or Shield Base ExeFS and Base RomFS data plus a writable Output Root. The workflow updates executable logic, event script behavior, and supported dialogue together.

## How To Use It

1. Open **Advanced Editors > Hyper Training**.
2. Choose a minimum level from 1 through 100.
3. Stage the change, review the plan, and apply it.

Use **Restore Vanilla** to put the supported cutoff and related output back to their base behavior.

## Example

If you set the minimum to level 50, the NPC preflight, the eligible-Pokemon checks, and the picker presentation must all agree that a level 50 Pokemon is eligible. The matching supported dialogue is staged with the same value so the English prompt does not continue to describe the vanilla cutoff.

## Coordinated Data Flow

```mermaid
flowchart LR
    A["One selected minimum level"] --> B["Executable eligibility checks"]
    A --> C["Event-script behavior"]
    A --> D["Supported English dialogue"]
    B --> E["One reviewed plan"]
    C --> E
    D --> E
```

This is a coordinated edit rather than three independent settings. Applying only part of the plan can create a screen that looks eligible while the event script still refuses the Pokemon, or the reverse.

## Target Fields

| Output | Stored responsibility |
| --- | --- |
| `romfs/bin/script/amx/hyper_training.amx` | The NPC's minimum-level comparison at the mapped AMX cell. |
| `romfs/bin/message/English/script/sub_event_007.dat` | Supported English lines that display the requirement. |
| `exefs/main` | Preflight, eligible-slot, gray-out, and selected-detail comparisons. |

The executable comparisons are build-specific:

| Check family | Sword 1.3.2 | Shield 1.3.2 |
| --- | ---: | ---: |
| Preflight compare | `main.text+0x00F98F18` | `main.text+0x00F98F48` |
| Eligible-slot compare and branch | `main.text+0x00F9A314` | `main.text+0x00F9A344` |
| Gray-out compare and branch | `main.text+0x00F9A334` | `main.text+0x00F9A364` |
| Selected-detail compare and branch | `main.text+0x00F9E4C0` | `main.text+0x00F9E4F0` |

Custom output changes the comparison immediate to the selected level and uses the supported lower-than branch behavior. Level 100 restores the base script and executable semantics instead of creating a second custom state.

## Output And Safety

KM Editor writes the confirmed cutoff in `exefs/main`, including the preflight, eligible-slot, and gray-out picker checks, plus the matching event-script and English dialogue changes.

Executable output is limited to Hyper Training-owned ranges and preserves Catch Cap, IV Screen, Royal Candy, and other supported owners.

## Common Problems Or Limits

- **The NPC still refuses:** confirm every planned file was written and the event-script output is loading.
- **The picker still rejects or grays out an eligible Pokemon:** the executable checks and script output are out of sync. Reapply the current cutoff and confirm the active mod uses the same Output Root.
- **Dialogue in another language still shows the vanilla level:** only the English dialogue entry is updated. The gameplay checks still use the selected cutoff.
- **Staging is blocked:** the selected executable is unsupported or an owned range was changed by another mod.

Related: [[Hook Architecture]], [[IV Screen]], [[Sword and Shield Troubleshooting]]
