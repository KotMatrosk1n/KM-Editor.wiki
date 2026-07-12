# Hook Architecture

Several Sword and Shield features write targeted executable or script changes. KM Editor gives every supported feature an explicit owner so installing or removing one feature does not erase another.

## The Ownership Model

There are three main output families:

| Family | Examples | Ownership rule |
| --- | --- | --- |
| Bag event script | Bag Hook, Royal Candy startup grant, Starting Items | Managed Bag Hook slots and known script cells |
| RomFS data | Item tables, text, shops, placement, scripts | Known rows, fields, or generated files |
| Executable output | Catch Cap, IV Screen, Hyper Training, Shiny Rate, Royal Candy, Type Chart, Fashion Unlock, 60FPS Patch, Profanity Filter | Reserved non-overlapping byte ranges |

[[Gym Uniform Removal]] uses a separate build-specific patch file rather than sharing generated `exefs/main`.

## What This Means For Users

- The selected game and executable build must match.
- A feature installs only when its bytes are vanilla or already recognized as its own.
- A `foreign` or `blocked` status means KM Editor will not guess who owns the conflicting bytes.
- Uninstall restores only the feature's owned bytes or files.
- A generated executable is removed only when it has returned to base semantics and no supported owner remains.

## Safe Workflow

1. Validate clean Base RomFS and Base ExeFS paths.
2. Install or stage one feature through its own page.
3. Review diagnostics and the planned output.
4. Apply, then reopen the feature to verify its status.
5. When uninstalling, use that feature's own restore action.

Do not replace generated executable output with another mod without resolving the conflict. Whole-file replacement bypasses the ownership model.

## Dependencies

Bag Hook is required only by its slot-based dependents, currently Royal Candy and Starting Items. Other advanced editors are independent even when they share the generated executable file.

Related: [[Bag Hook]], [[ExeFS Patches]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
