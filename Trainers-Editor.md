# Trainers Editor

This page covers Sword and Shield trainer records, teams, battle setup, items, stored money, AI flags, and Dynamax-related fields. Other game families use their own trainer pages.

## Before You Start

Validate the correct game and Output Root. Trainer names and classes come from the selected game's text and trainer files.

## How To Use It

1. Open **Editors > Trainers** and search the displayed trainer name. Search ignores case and surrounding spaces; IDs, party members and source metadata are not name matches.
2. Confirm the class, battle type, source, and team size.
3. Edit trainer setup or one of the six party slots.
4. Continue with other trainer records or party slots as needed, then choose **Stage Trainer Changes** once.
5. Review the combined pending fields in [[Changes and Apply]] before applying.

## Example

To strengthen one trainer, raise an occupied party member's level, choose supported moves, and use **MAX IV** if all six stored IVs should be 31. A fixed item handed out after battle may still come from a mapped event script and belongs in [[NPC Item Gift]], not the raw trainer `Gift` field.

## Important Fields

Mapped controls can include class, class ball, battle type, the stored money value, battle items, party species and form, level, held item, moves, gender, ability, nature, shiny state, Dynamax permission, Gigantamax, Dynamax level, EVs, IVs, and all 13 mapped AI flags.

Disabling Dynamax for an applicable party member also disables incompatible Dynamax-level and Gigantamax controls in the UI.

The raw trainer `Gift` field is not the editor for fixed defeated-trainer or NPC item rewards. Use [[NPC Item Gift]] for confirmed scripted item grants.

**MAX IV** stages all six IVs at 31 for every occupied party slot on the selected trainer. Empty slots are skipped, and IVs already at 31 do not create extra pending fields.

## Base Prize Money

The Base prize money dropdown shows amounts calculated from the last occupied trainer party slot's level and the stored rate:

```text
base prize = last occupied party slot level x rate x 4
rate = whole number from 0 through 255
```

For a last occupied slot at level 25, rate 60 gives a base prize of 6,000. A higher level Pokemon earlier in the team does not replace that last slot's level in Sword and Shield. Player bonuses can increase the actual award. The dropdown stores the rate, not a fixed cash amount, so changing the last slot or its level changes the displayed amounts. Legends Z-A uses a different calculation.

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

Species edits depend on both the party file and its matching trainer header, even when the party count stays the same. For example, replacing a species in a valid custom two member party checks that party against its current header rather than the original one member header. An unchanged header is a read dependency, not an extra write target. A header changed after Review requires another Review, and a declared count that disagrees with the actual party remains invalid.

## AI Flags And Reviewed Repair

The thirteen known bits select native move, item and switching routines. Fire Gym Rival is bit 6 (`0x0040`); Switch Pokemon is bit 12 (`0x1000`). Enabling one does not imply the other, and selecting switching does not guarantee the battle allows a switch. Unknown upper bits remain preserved.

[Fix AI Flags](Fix-AI-Flags) reviews possible legacy switching selections and stages an explicit repair. It does not reinterpret flags on load, change custom scripts or assume every candidate was an error.

## Output And Safety

**Stage Trainer Changes** submits ordinary trainer fields and party drafts retained across trainers in one ordered batch. A failed Stage keeps the drafts; a successful Stage clears only the values that were submitted. **MAX IV** remains a separate action for the selected trainer.

A copied party member stays reusable for compatible slots. Fill empty slots consecutively: a valid local draft in the preceding slot permits the next paste without staging in between, but a genuine gap remains invalid. For example, copy an occupied first slot, paste into slots 2 and 3, adjust their levels, then stage the team once. Empty species-zero slots are not Egg records.

## Loading And Refresh

Party edits load the selected and pending trainers and check restoration assets for the Pokemon assigned by those drafts. Unrelated installed Pokemon do not become dependencies of every party edit. A class ball change includes other trainers sharing that class because they use the same class data.

After Apply, known party edits refresh the affected trainer rows and retain the other loaded rows. The first complete trainer browse still reads the full catalog. Stage, Review, writing, and refresh are separate steps; their duration also depends on the files and shared dependencies required by the plan. See [Changes and Apply](Changes-and-Apply#loading-and-refresh-scope) for the wider workflow.

## Common Problems Or Limits

- **An item reward did not change:** it may be a scripted grant, not trainer-table data.
- **A team has the wrong version-exclusive trainer:** confirm Sword versus Shield routing.
- **A control is disabled:** another field, such as Dynamax permission, may own that dependency.

Related: [[NPC Item Gift]], [[Moves Editor]], [[Pokemon Editor]], [[Sword and Shield Troubleshooting]]
