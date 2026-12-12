# Starmobiles Editor

The Starmobiles editor changes Team Star boss levels and supported battle values in Scarlet and Violet. Open **Editors > Starmobiles**, directly below Trainers. Each boss has its own selector: Segin, Schedar, Navi, Ruchbah, and Caph.

## How To Use It

1. Validate a Scarlet or Violet project in [[Project Setup]].
2. Open Starmobiles and choose **Start Editing**.
3. Select a boss and adjust its supported fields. You can keep drafts for several bosses before staging.
4. Choose **Stage**, then open [[Changes and Apply]] to review and write output.

**Reset to vanilla** restores the selected boss's original editable values as a draft. It leaves other bosses and unrelated pending changes alone. Stage and apply the reset to write it. **Cancel** follows the same session cancellation flow as other shared editors.

## Supported Fields

| Field | Stored meaning and limits |
| --- | --- |
| Level | Integer from 1 through 100; does not recalculate the fixed stats |
| HP, Attack, Defense, Special Attack, Special Defense | Fixed battle values from 1 through 255 |
| HP multiplier | Separate integer multiplier from 1 through 100 |
| Speed | Read only effective value set by the signature move during battle setup |
| Type 1 and Type 2 | Two native type slots, using the normal 18 type IDs |
| Ability | Ability identifier selected from the game's catalog |
| Move 1 | Locked signature move |
| Moves 2, 3, and 4 | Supported ordinary moves from the game's catalog |

The fixed stats are not ordinary species base stats. For example, HP 80 with multiplier 2 gives 160 HP. Changing level from 20 to 30 does not recalculate HP, Attack, or the other fixed values. Level can still affect calculations that use level directly, so an unchanged Attack value does not mean identical battle damage.

Choose the same type in both slots for a single type or different types for a dual type. Empty move slots must be at the end of the moveset. Signature moves cannot be replaced or assigned to the ordinary slots. Held items, EVs, IVs, and nature are not exposed because this editor does not have supported fields for them.

## Star Barrage Rosters

1. Open **Star Barrage** under **Starmobiles** and choose a **Squad**.
2. Under **Roster**, select **Original** or **Rematch**.
3. Choose **Start Editing**, select a roster entry, and set its species and form. The **Slots** column shows how many appearances use that entry in this roster.
4. Choose **Stage**, review and apply in **Changes**, then reopen the roster to verify it.

The roster writer uses `world/data/ajito/AjitoPokemon/AjitoPokemon_array.bin` and `world/data/ajito/AjitoUnit/AjitoUnit_array.bin`. Star Barrage changes the selected roster entry wherever it is used in that squad and round. Shared records used by other rosters and the boss's Starmobile stats keep their other uses.

## Why Speed Is Different

Battle setup overwrites the stored Speed value while assigning the locked signature move. The effective Speed is the low byte of that move's identifier, rather than the stored stat field.

| Starmobile | Signature move ID | Effective Speed |
| --- | ---: | ---: |
| Segin | 897 | 129 |
| Schedar | 896 | 128 |
| Navi | 898 | 130 |
| Ruchbah | 900 | 132 |
| Caph | 899 | 131 |

The editor displays that effective value and rejects edits to stored Speed. Changing the stored field would otherwise suggest a battle effect that does not survive setup.

## Source And Output Ownership

The editor reads `world/data/danbattle/boss/dan_car_battle_data/dan_car_battle_data_array.bin`. Supported loose output takes precedence over clean base data through the normal Scarlet and Violet source rules. Each row carries boss and difficulty identifiers, trainer and event bindings, fixed stats, moves, and traits.

Trainer and event IDs are bindings, not editable trainer team fields. The technical section exposes them for identification. Changing an ordinary trainer party does not replace the Starmobile table's fixed values.

```mermaid
flowchart LR
    A["Current boss table"] --> B["Supported field draft"]
    B --> C["Stage against source revision"]
    C --> D["Review exact targets"]
    D --> E["Standalone, Trinity Mod Manager, or Trinity Bypass"]
    F["Clean base boss table"] --> G["Reset selected boss"]
    G --> B
```

The writer changes supported scalar values in place and preserves the table layout, bindings, and unrelated bytes. The output mode controls the destination layout; it does not change the meaning of a stat. An existing field must be present in the source to be editable. Creating new rows or expanding the table is unsupported.

Staged values include their source revision and previous value. A changed source, duplicate field, invalid range, unsupported move, or stale review stops the write. Reload the current source and restage the intended values before reviewing again. Original restoration matches boss, difficulty, trainer, and event identity against the clean base table instead of assuming that row position alone proves identity.

Related: [Scarlet and Violet Overview](Scarlet-and-Violet-Overview), [Trainers](Scarlet-and-Violet-Trainers-Editor), [[Changes and Apply]], and [[History]].

## Repeated Edits And Long Output Paths

Deeply nested Windows output folders remain usable after the first file is created. Pending Starmobile edits also remain valid after generated output is deleted, with current vanilla fallback and a fresh review. Combined move assignments are checked against the final staged Moves data, so disabling an assigned move cannot produce a partial valid looking output.
