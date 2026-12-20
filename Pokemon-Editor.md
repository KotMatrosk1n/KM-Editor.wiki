# Pokemon Editor

The Sword and Shield Pokemon editor changes personal data, forms, base stats, abilities, evolutions, level-up learnsets, and compatibility groups.

## Before You Start

Validate a writable Sword or Shield project. Select the form-specific record you actually intend to change; forms have separate personal rows.

## How To Use It

1. Open **Editors > Pokemon** and search by Pokemon name.
2. Select a record and review its form and source.
3. Edit personal fields, evolution rows, learnset rows, or compatibility.
4. Stage the Pokemon, then review all pending values in [[Changes and Apply]].

## Example

To change when a Pokemon evolves, select the correct form-specific personal record, edit the mapped evolution method or argument and target, then stage that Pokemon. If you also add a level-up move, both changes can be reviewed together even though they belong to separate linked tables.

## Important Fields And Behavior

- Base stats, types, abilities, held-item slots, catch rate, base experience, growth, size, gender, and form metadata where mapped.
- Evolution method, argument, target species, form, and level.
- Level-up move and level rows.
- Compatibility toggles grouped by their source table.

The evolution item selector uses the actual Sword and Shield item ID. It includes items referenced by evolution routes even when item metadata lacks an evolution flag. Names come from game text, independently of the interface language. For example, Auspicious Armor and Malicious Armor show their item names instead of a generic Item label. Existing custom values are preserved and displayed by ID and name when a matching item can be resolved.

## Copy A Learnset

Use the learnset copy and paste actions to replace the entire level-up learnset of a compatible Pokemon record. Review the resulting rows in level order, then stage the destination when ready. The pasted rows stay in the draft until Stage.

## Linked Record Model

```mermaid
flowchart LR
    A["Selected Pokemon and form"] --> B["Personal data"]
    A --> C["Evolution rows"]
    A --> D["Level-up learnset"]
    A --> E["Compatibility groups"]
    B --> F["One staged Pokemon change set"]
    C --> F
    D --> F
    E --> F
```

The editor groups these records by Pokemon for workflow purposes, but it does not collapse forms into one row. This is why confirming the form before staging is important.

## Wild Held Items

The three item slots belong to each species and form's personal data and are shared across encounter locations. The same values appear in [Held Item Chance](Held-Item-Chance) and [Wild Encounters](Wild-Encounters-Editor). They are not independent percentages or an extra item per encounter row. Use Held Item Chance for normal and boosted rates, including the stock matching first two slots exception and per Pokemon overrides.

An invalid slot encoded as `65535`, read as `-1`, displays as **None** with a warning. Opening the editor does not repair files. A successful stage in the Pokemon editor adds ordinary pending corrections to `0`, visible in Changes before Apply. Empty or failed stages add no corrections, and an explicit valid held item choice takes priority. For example, staging a stat edit can include these reported item repairs while preserving a different item you deliberately selected.

## Compatibility Groups

Use **Enable All**, **Disable All**, or **Restore Vanilla** for a supported compatibility group. These actions include eligible entries hidden by search. The changes remain in the local draft until staged; Cancel discards them and a failed stage preserves the draft for correction.

TM and TR compatibility uses each machine's exact bit position. Two machines teaching the same move remain separate compatibility choices.

## Data Files

| Domain | Virtual path |
| --- | --- |
| Personal rows and compatibility bits | `romfs/bin/pml/personal/personal_total.bin` |
| Level-up learnsets | `romfs/bin/pml/waza_oboe/wazaoboe_total.bin` |
| Evolution sets | `romfs/bin/pml/evolution/evo_###.bin`, keyed by personal ID |

One staged Pokemon change set can therefore produce more than one output file. Personal and learnset tables are shared files, while an evolution set has its own personal-ID filename. The plan groups them for review without pretending they have one storage layout.

## Output And Safety

Personal, evolution, and learnset changes for one Pokemon can be staged together. KM Editor stages only the changed rows and keeps form records separate.

## Common Problems Or Limits

- **The wrong form changed:** confirm the selected personal row before staging.
- **An item or move is absent:** options are filtered to records the selected game can use.
- **Evolution text shows a numeric fallback:** the custom value is preserved, but its name may not exist in the loaded item data.

## Restored Species

[Restore Missing Pokemon](Restore-Missing-Pokemon) supplies compatible defaults for supported missing species under their original IDs. After staging or applying a restoration, ordinary supported stats, moves, abilities, and other fields remain editable. Presence alone cannot create the required resources. The restoration workflow owns availability changes and checks dependent references before removal.

Related: [[Moves Editor]], [[Items Editor]], [[Wild Encounters Editor]], [[Sword and Shield Troubleshooting]]

## Minimum levels for item evolutions

Set a minimum level on **Use Item**, **Use Item Male**, **Use Item Female**, or **Use Item Wormhole**. A value of 0 removes the level restriction. Other conditions, including the item and gender, still apply.

In an existing project, open **Check Integrity** in the pokemon editor. Check the source, target form, method, item, and minimum level in each row. This check includes staged changes, restored forms, and every branch, even if your search hides a species. Review and apply the repair if offered.

The game stores the level in each evolution slot. The repair updates the shared check used by the Bag and the evolution in `exefs/main`. Applying just the repair leaves the evolution table intact. KM Editor recognizes an existing fix and stops if another patch conflicts.

## Restored Mega learnsets

**Sync Learnset** copies moves from the corresponding base form, including changes already saved to the session. Stage the base form's learnset first if you want to include new moves.

## Evolution Moves

Learnset level **0** identifies a move learned on evolution. Enter 0 to set an evolution move; the writer converts it to the game's native marker while preserving unrelated row data. Adding or editing a row uses the same convention.
