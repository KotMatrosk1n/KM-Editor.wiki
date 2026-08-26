# Dynamax Adventures

Dynamax Adventures is a conservative Sword and Shield editor for supported normal-route Pokemon rows in the Max Lair table. It is not a general boss or route generator.

## Before You Start

Validate Base RomFS, matching Sword or Shield Base ExeFS, and a writable Output Root. Identity edits need both the loose Adventure table and verified executable mirrors to agree.

## How To Use It

1. Open **Advanced Editors > Dynamax Adventures**.
2. Select one normal-route row and review its source and vanilla values.
3. Edit only the enabled fields.
4. Stage the row, review its dedicated plan, and apply it before moving to another row.

Use **Route Planner** separately when you want to preview or search seeds. Route planning does not stage an Adventure table edit.

Identity changes should plan both the Adventure table and `exefs/main`. Scalar-only changes normally need only the table.

## Example

Changing only a supported row's level from 65 to 70 is a scalar edit and should remain in the Adventure table. Replacing the Pokemon with another permitted normal-route species changes identity, so the plan should also update the verified executable mirrors. This distinction is visible before apply.

## Data Flow

```mermaid
flowchart TD
    A["Edit one normal-route row"] --> B{"Does Pokemon identity change?"}
    B -->|"No"| C["Patch supported fields in the Adventure table"]
    B -->|"Yes"| D["Patch the Adventure table"]
    D --> E["Patch the owned executable mirrors"]
    C --> F["Apply one reviewed plan"]
    E --> F
```

## Supported Fields And Rules

For normal-route rows, the editor can support safe species replacements, Gigantamax state, legal moves, ability roll, level 1 through 100, guaranteed perfect-IV count, and fixed IV overrides for Attack, Defense, Sp. Atk, Sp. Def, and Speed. A fixed HP override is not exposed.

Replacement species are filtered conservatively. They must exist in Sword and Shield, use form 0, fit the supported normal-route class, and avoid boss, legendary, mythical, fusion, duplicate, or other special categories. Move choices must be usable and legal for the selected species and level, apart from preserved vanilla exceptions.

Some FlatBuffer rows omit optional fields. A missing option is not safely writable merely because another row stores it.

Move edits follow the selected Pokemon and edited level. New choices must be usable in Sword and Shield and learnable through the supported level-up, machine, or tutor data. All four slots remain populated for edited Pokemon, apart from exact preserved vanilla empty-slot exceptions. Dropping the level can also make a formerly preserved vanilla exception illegal.

Ability values `0`, `1`, and `2` represent Ability 1, Ability 2, and Hidden Ability. That semantic choice is separate from storage: if the selected FlatBuffer row omits the ability field, the editor cannot add a nondefault value without changing the row shape, so the unavailable choice stays hidden.

## Adventure Table Layout

The supported table is:

`romfs/bin/appli/chika/data_table/underground_exploration_poke.bin`

| Property | Canonical value |
| --- | ---: |
| Byte length | `23,296` |
| Total rows | `273` |
| Normal-route rows | `226`, indexes `0` through `225` |
| Boss rows | `47`, starting at index `226` |

This is a FlatBuffer whose default-valued fields can be omitted from individual rows. A full record rebuild can materialize those missing fields and produce a larger file that still parses but no longer has the canonical shape. KM Editor therefore patches supported values in place, preserves the `23,296`-byte length, and blocks non-restore edits against a mismatched layered table.

## Executable Mirrors

For species or form changes, the table must stay synchronized with a six-byte-per-row summary at `main.ro+0x00774054`:

| Summary byte | Stored value |
| --- | --- |
| `+0x00` | Single-capture flag |
| `+0x01` | Opaque padding preserved from the source row |
| `+0x02..+0x03` | Signed little-endian species ID |
| `+0x04` | Signed form value |
| `+0x05` | Signed shiny-roll value |

The supported plan also owns the known Local, Nest, and Adventure species, form, and Gigantamax mismatch branches in `main.text`. A Gigantamax-only change needs that validator state but does not add a field to the six-byte summary. The table, required summary fields, and validator state must agree. A scalar edit does not need executable mirrors because none of those identity fields changed.

## Output And Safety

KM Editor patches normal rows in place rather than rebuilding the whole table. That preserves omitted defaults and original row shape. Supported identity changes also patch only the reserved executable mirror ranges.

Final bosses, boss moves and metadata, ball, version, shiny, capture, story, OT-gender, route, and session projections remain blocked.

## Route Planner And Save Seed

Route Planner can preview one supported seed as six rental choices and ten encounter choices. You can set the NPC teammate count from zero through three, require one or more known encounter row numbers, and search a bounded consecutive seed range for matches.

Writing a seed requires a Sword or Shield save configured in [[Project Setup]]. KM Editor confirms the action, verifies the selected save and current seed, creates a backup, replaces the save atomically, and verifies the written seed and checksums. If replacement fails, it attempts to restore the previous save and reports whether a recovery copy is available.

Close the game before writing. Start a fresh Dynamax Adventure afterward because continuing an active route may keep older route state. The planner supports the verified route table and save layouts only; it is not a boss editor, an unbounded seed search, or a general save editor.

## Common Problems Or Limits

- **A Pokemon is missing from the selector:** it is outside the verified normal-route replacement class or already conflicts with a route or boss row.
- **An ability is missing:** that row may omit the ability field.
- **A move is rejected:** it is not legal for the edited Pokemon at that level.
- **Boss controls are read only:** boss editing is intentionally unsupported.
- **A plan unexpectedly patches executable output for only a scalar change:** cancel and report it.

Related: [[Pokemon Editor]], [[Moves Editor]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
