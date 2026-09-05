# Legends Z-A Gift Pokemon Editor

Gift Pokemon changes supported scripted rewards. Most gifts are one editable Pokemon payload; starter choices are displayed as one gift even when the scene row and later received Pokemon are stored in linked rows.

## Typical Workflow

1. Open **Gift Pokemon** and select the reward by its readable label or Event Label.
2. Choose **Start Editing**.
3. Change the Pokemon instance fields you need and save the local draft.
4. Review every linked pending field in **Changes**.
5. Apply the reviewed output, then reopen Gift Pokemon to confirm the effective result.

## What You Can Edit

* species and form;
* level and held item;
* ability mode, nature, gender, and shiny mode;
* four move slots;
* guaranteed perfect IV count and individual IVs.

Species choices come from Pokemon marked present in Z-A Pokemon Data. Readable choices are used for empty moves and game default or automatic values.

The **Remove Gift Shiny Lock** action stages the displayed unlocked or default shiny mode for every currently locked supported gift. It joins the same Gift Pokemon edit session and does not write output directly.

## Starter Gifts

Some starters have an intro row and a later gameplay row. KM Editor stages both together so the selected starter remains consistent when it is actually received. Review all linked changes before applying.

Staging adds mapped fields to the active Changes session. It does not rewrite unrelated gift or script data.

```mermaid
flowchart LR
    A["One displayed starter gift"] --> B["Intro or scene row"]
    A --> C["Later received-Pokemon row"]
    B --> D["One linked Gift Pokemon change"]
    C --> D
    E["Ordinary gift"] --> F["One received-Pokemon row"]
    F --> G["Gift Pokemon change"]
```

The linkage is ownership, not duplication. A starter species change is staged for every verified row that must agree; an ordinary gift change remains limited to its own mapped row.

## Restoration Gifts And Alpha Settings

Supported fossil restoration gifts also expose **Alpha chance** and **Alpha level bonus**. Both values are whole numbers from 0 through 100. When Alpha chance is above 0, base level plus Alpha level bonus must not exceed 100.

For example, a level 70 restoration gift can use an Alpha level bonus of 30, but a bonus of 31 is rejected while Alpha chance is enabled. These controls belong only to verified restoration gifts; other gifts preserve their Alpha fields without presenting unsafe controls.

## Shared Review And Output

Gift edits can share a normal Changes session with other supported editors. Stage the Gift fields and any Pokemon, Trainer, Move, Encounter, or Shop edits, then Review the complete session once before output.

The received Pokemon data is owned by `world/ik_data/field/pokemon/pokemon_data/pokemon_data/pokemon_data_array.bin`. Standalone output places the changed data under `romfs` and includes the matching `romfs/arc/data.trpfd` descriptor. Trinity Mod Manager and Trinity Bypass use their respective data layouts without that descriptor. The mode changes packaging, not the Gift field values or verified starter linkage.

For example, change one ordinary gift's level and stage a Trainer team edit. Changes keeps separate logical rows for each editor and resolves their physical targets together. A valid Gift edit must not block that combined plan merely because it shares the session. Source and output changes after Review still require a fresh plan.

KM Editor 2.5.8 had an internal Gift fingerprint defect that could block both Gift-only and combined Review with a generic source-read message. Use 2.5.9 or later for this workflow. If final Review still fails, follow the affected resource and recovery guidance in [[Error Codes And Diagnostics]].

## Similar Pokemon In Other Editors

Gift Lucario is the separate level 50 received reward. The level 28 Lucario used temporarily in the Absol story fight is edited from that fight in [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]]. Changing one does not change the other.

Gift Absol is also separate from the boss encounter. The Gift Pokemon editor changes the received reward payload, not the encounter's boss row or scripted controller.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Trade Pokemon Editor|Legends-Z-A-Trade-Pokemon-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
