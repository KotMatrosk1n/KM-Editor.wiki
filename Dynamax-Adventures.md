# Dynamax Adventures

Dynamax Adventures is a conservative Sword and Shield editor for supported normal-route Pokemon rows in the Max Lair table. It is not a general boss or route generator.

## Before You Start

Validate Base RomFS, matching Sword or Shield Base ExeFS, and a writable Output Root. Identity edits need both the loose Adventure table and verified executable mirrors to agree.

## How To Use It

1. Open **Advanced Editors > Dynamax Adventures**.
2. Select one normal-route row and review its source and vanilla values.
3. Edit only the enabled fields.
4. Stage the row, review its dedicated plan, and apply it before moving to another row.

Identity changes should plan both the Adventure table and `exefs/main`. Scalar-only changes normally need only the table.

## Supported Fields And Rules

For normal-route rows, the editor can support safe species replacements, Gigantamax state, legal moves, ability roll, level 1 through 100, guaranteed perfect-IV count, and fixed IV overrides for Attack, Defense, Sp. Atk, Sp. Def, and Speed. A fixed HP override is not exposed.

Replacement species are filtered conservatively. They must exist in Sword and Shield, use form 0, fit the supported normal-route class, and avoid boss, legendary, mythical, fusion, duplicate, or other special categories. Move choices must be usable and legal for the selected species and level, apart from preserved vanilla exceptions.

Some FlatBuffer rows omit optional fields. A missing option is not safely writable merely because another row stores it.

## Output And Safety

KM Editor patches normal rows in place rather than rebuilding the whole table. That preserves omitted defaults and original row shape. Supported identity changes also patch only the reserved executable mirror ranges.

Final bosses, boss moves and metadata, ball, version, shiny, capture, story, OT-gender, route, and session projections remain blocked.

Seed planning and save-seed writing are not part of the current public desktop workflow.

## Common Problems Or Limits

- **A Pokemon is missing from the selector:** it is outside the verified normal-route replacement class or already conflicts with a route or boss row.
- **An ability is missing:** that row may omit the ability field.
- **A move is rejected:** it is not legal for the edited Pokemon at that level.
- **Boss controls are read only:** boss editing is intentionally unsupported.
- **A plan unexpectedly patches executable output for only a scalar change:** cancel and report it.

Related: [[Pokemon Editor]], [[Moves Editor]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
