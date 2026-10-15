# Hyper Training

Hyper Training changes Sword and Shield's minimum training level, its two payment items, and optionally adds the service to Pokemon Centers. The gameplay checks, party picker, scripts, and supported dialogue are prepared together.

## How To Use It

1. Validate matching Base ExeFS and Base RomFS data and a separate Output Root.
2. Open **Advanced Editors > Hyper Training** and select **Start Editing**.
3. Choose a minimum level from 1 through 100 and the payment items for selected stats and all stats.
4. Optionally enable the Pokemon Center service, then stage, review, and apply.

The Center option defaults off. When enabled, the shared service NPC offers training before Champion status, using the selected level and items. Later Hyper Training changes synchronize that service. Restore Vanilla restores the owned settings and removes the optional service while preserving unrelated edits.

## Payment And Eligibility

Bottle Cap and Gold Bottle Cap replacements are independent. The original quantity rules and selected stat versus all stat behavior remain in force. The picker uses an inclusive minimum while retaining native egg restrictions and unrelated exact level filters.

For example, a minimum of 50 admits an eligible level 50 Pokemon in both the service and its picker. Changing the selected stat payment item does not change the all stat payment item. With neither configured item available, the service reports the missing payment and exits.

## Coordinated Sources

| Output | Responsibility |
| --- | --- |
| `romfs/bin/script/amx/hyper_training.amx` | Original service checks and payment behavior. |
| `romfs/bin/script/amx/battle_man.amx` | Optional shared Pokemon Center service. |
| `romfs/bin/message/<language>/script/sub_event_007.dat` | Supported original service requirement and payment wording. |
| `romfs/bin/message/<language>/script/sub_event_129.dat` and its `.tbl` partner | Added Center dialogue and keyed messages when enabled. |
| `exefs/main` | Supported payment lookups and the actual Hyper Training picker filter. |

```mermaid
flowchart LR
    A["Level and two payment items"] --> B["Original service"]
    A --> C["Eligible party picker"]
    A --> D["Optional Center service"]
    B --> E["Review coordinated output"]
    C --> E
    D --> E
```

The actual mode 4 picker configures its level filter at `main.text+0x00E06C24` in Sword or `main.text+0x00E06C54` in Shield. Its shared predicate distinguishes the custom inclusive minimum from other exact level filters. Earlier KM output that changed EXP presentation sites is recognized only for selective migration and removal; those sites are not the current picker implementation.

Payment dialogue is supported across the ten game text languages when their original resources are available. The added Center service supplies its matching localized dialogue. Independent custom Text changes retain their own ownership.

## Output And Recovery

Reapply the selected settings to migrate recognized older output and correct picker icons. Apply the complete reviewed plan so script, item, and executable choices agree. Unknown changes to protected instructions or unsupported sources block the operation. Current compatible edits from other executable and script owners are preserved.

[IV Screen](IV-Screen) separately controls the effective IV presentation. It shows 31 for trained stats while retaining raw IVs for untrained stats; changing the training minimum does not itself install that display patch.

Related: [Hook Architecture](Hook-Architecture), [IV Screen](IV-Screen), and [Sword and Shield Troubleshooting](Sword-and-Shield-Troubleshooting).
