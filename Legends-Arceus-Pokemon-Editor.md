# Legends Arceus Pokemon Editor

Use Pokemon Data to adjust supported species and forms, their learned moves and mastery levels, evolution conditions, and move tutor compatibility. These are shared game defaults, not edits to Pokemon already stored in a save.

## How To Use It

1. Validate a [PLA project](Legends-Arceus-Overview#project-setup), then open Pokemon Data.
2. Search the Pokemon table and choose a species and form.
3. Start Editing and use the personal data, learnset, evolution, and compatibility groups. Tutor catalog controls describe the shared tutor slots.
4. Stage your changes, inspect Changes, and Apply.

The familiar layout keeps related data together. Bulk base experience actions, compatible row clipboard actions, and learnset row controls still create drafts for review. They do not immediately rewrite game files.

## Personal Data

Supported controls include six base stats, types, catch rate, growth rate, base experience, and base friendship. Base experience is a 16 bit value from 0 through 65,535, not an 8 bit value capped at 255. Identity, presence, and unrelated personal fields are preserved.

A stat change affects the selected species/form record. It does not assign that Pokemon to a trainer or encounter. Use those editors separately.

## Learnsets And Mastery

Each learnset row has a move, learn level, and mastery level. The two level fields are distinct and accept values from 0 through 100. Use the editor's supported add, remove, and reorder actions rather than changing a row's identity outside the editor.

For example, teaching a move at level 12 and mastering it at level 20 needs two values in the same row. Raising the learn level alone does not intentionally change its mastery level.

## Evolutions And Tutors

Evolution arguments depend on the selected method. Item, move, species, level, and form choices are validated in context. The special form value `65535` preserves the source form where supported; it is not a new form number. Unsupported evolution methods remain protected.

Tutor compatibility uses 61 stable slot identities. The tutor catalog selects each slot's move and price; a Pokemon's compatibility flags refer to those slots. Changing a catalog move therefore changes what that slot offers to every compatible Pokemon. It is not a change for only the currently selected species.

## Data Ownership

| Data | RomFS resource |
| --- | --- |
| Personal fields and tutor flags | `bin/pml/personal/personal_data_total.perbin` |
| Learned moves and mastery | `bin/pml/waza_oboe/waza_oboe_total.wazaoboe` |
| Evolutions | `bin/pml/evolution/evolution_data_total.evobin` |
| Tutor slots and prices | `bin/appli/wazaremember/bin/wazashop_table.bin` |

The writer preserves untouched records and fields, checks source identities again during Review and Apply, and combines compatible changes to shared files. Staged Text changes can update displayed names without changing these record identities.

Related: [Moves](Legends-Arceus-Moves-Editor), [Text](Legends-Arceus-Text-Editor), and [Editing Workflow](Editing-Workflow).
