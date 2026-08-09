# Trainers Editor

The unprefixed Trainers editor page covers Sword and Shield trainer records, teams, battle setup, items, stored money, AI flags, and Dynamax-related fields. Other game families use their own trainer pages.

## Before You Start

Validate the correct game and Output Root. Trainer names and classes come from the selected game's text and trainer files.

## How To Use It

1. Open **Editors > Trainers** and search for a trainer.
2. Confirm the class, battle type, source, and team size.
3. Edit trainer setup or one of the six party slots.
4. Stage the trainer and review all pending fields in [[Changes and Apply]].

## Example

To strengthen one trainer, raise an occupied party member's level, choose supported moves, and use **MAX IV** if all six stored IVs should be 31. A fixed item handed out after battle may still come from a mapped event script and belongs in [[NPC Item Gift]], not the raw trainer `Gift` field.

## Important Fields

Mapped controls can include class, class ball, battle type, the stored money value, battle items, party species and form, level, held item, moves, gender, ability, nature, shiny state, Dynamax permission, Gigantamax, Dynamax level, EVs, IVs, and all 13 mapped AI flags.

Disabling Dynamax for an applicable party member also disables incompatible Dynamax-level and Gigantamax controls in the UI.

The raw trainer `Gift` field is not the editor for fixed defeated-trainer or NPC item rewards. Use [[NPC Item Gift]] for confirmed scripted item grants.

**MAX IV** stages all six IVs at 31 for every occupied party slot on the selected trainer. Empty slots are skipped, and IVs already at 31 do not create extra pending fields.

## Record Boundaries

```mermaid
flowchart LR
    A["Selected trainer"] --> B["Trainer setup, items, money, and AI flags"]
    A --> C["Up to six party records"]
    B --> D["One staged trainer change set"]
    C --> D
    E["Mapped event script"] --> F["Fixed NPC item grant"]
```

The interface groups trainer and party data for one review, while scripted rewards remain outside that data model.

## Data Files

| Domain | Virtual path root |
| --- | --- |
| Trainer setup | `romfs/bin/trainer/trainer_data/` |
| Party slots | `romfs/bin/trainer/trainer_poke/` |
| Trainer classes | `romfs/bin/trainer/trainer_type/` |

Trainer setup and party records are keyed separately even though the screen presents them together. Staging preserves that split, and the plan can write the trainer file, party file, or both depending on which fields changed. Class data supplies mapped class metadata; names and labels come from message data.

## Output And Safety

Trainer and party changes stage together for the selected record. Empty party slots can be filled or cleared only through supported fields.

## Common Problems Or Limits

- **An item reward did not change:** it may be a scripted grant, not trainer-table data.
- **A team has the wrong version-exclusive trainer:** confirm Sword versus Shield routing.
- **A control is disabled:** another field, such as Dynamax permission, may own that dependency.

Related: [[NPC Item Gift]], [[Moves Editor]], [[Pokemon Editor]], [[Sword and Shield Troubleshooting]]
