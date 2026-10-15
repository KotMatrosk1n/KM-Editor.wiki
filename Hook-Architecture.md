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

```mermaid
flowchart TD
    A["Verified clean base"] --> C["Ownership-aware planner"]
    B["Current recognized output"] --> C
    D["Requested feature change"] --> C
    C --> E{"Do all owned cells match a known state?"}
    E -->|"Yes"| F["Change only that owner's cells"]
    E -->|"No"| G["Report foreign or blocked"]
    F --> H["Preserve every other owner"]
```

The planner separates three ideas:

- **Identity** proves that a known feature layout is present, usually through a marker, complete instruction shape, or deterministic generated file.
- **Ownership** defines the exact byte ranges, records, slots, or files that feature may change.
- **Payload** is the user-controlled value inside that owned area, such as nine Catch Cap bytes or one Bag Hook item ID and quantity.

A marker without the rest of the owned shape is partial output, not permission to overwrite. Likewise, a familiar path without a matching record or generated hash does not prove file ownership.

## Current Owner Matrix

| Owner | Primary target | Ownership boundary |
| --- | --- | --- |
| 60FPS Patch | `exefs/main` plus managed timing RomFS files | Fixed `main.text` sites and deterministic generated files recorded by its manifest. |
| Bag Hook | `romfs/bin/script/amx/main_event_0020.amx` | Shared caller, V2 marker, and 20 regular slots. |
| Catch Cap | `exefs/main` | Display hook, nine-byte table, runtime gate, marker, returns, and caves. |
| Hyper Training | AMX, supported localized messages, and `exefs/main` | Training level, two payment items, the mode 4 party picker, and optional Pokemon Center service. See [Hyper Training](Hyper-Training). |
| IV Screen | `exefs/main` | Summary call sites, wrapper caves, X-toggle refresh, EV-layer suppression, and marker fragments. |
| Shiny Rate | `exefs/main` | One eight-byte reroll-loop control range. |
| Type Chart | `exefs/main` | One 324-byte `main.ro` table. |
| Fashion Unlock | `exefs/main` | Two eight-byte ownership getter stubs. |
| Profanity Filter | `exefs/main` | One owned call-result instruction. |
| Dynamax Adventures | Adventure table and conditional `exefs/main` mirrors | In-place normal rows; summary and mismatch branches only for identity edits. |
| Royal Candy | Item data, text, Bag Hook slot 1, acquisition rows, and `exefs/main` | Exact item row/index, mapped text rows, one slot, 29 verified substitutions, and reserved executable routes. |
| Starting Items | Bag Hook slots 2 through 20 | Payload-only item and quantity cells. |
| Gym Uniform Removal | `exefs/<build-id>.ips` | One recognized build-specific IPS32 artifact. |

The ledger uses different ownership strengths. A feature can own an entire generated file, own one record inside a shared file, write payload inside another owner's structure, require exact preservation of a source file, or reserve executable bytes that no other allocator may claim. These distinctions are why cleanup cannot be based on filenames alone.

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

## Conflict Example

Assume Catch Cap and IV Screen are both installed. Removing IV Screen starts from the current generated executable, restores only the IV Screen ranges to base, and leaves the Catch Cap ranges in place. If an outside mod has changed an IV Screen hook site to an unknown instruction sequence, the removal is blocked because restoring base there could destroy that mod's work.

## Restore Decision

```mermaid
flowchart TD
    A["Start from current generated executable"] --> B["Verify base and output use one supported build"]
    B --> C["Verify the selected owner's complete current shape"]
    C --> D["Copy only that owner's base ranges"]
    D --> E{"Does another owner remain?"}
    E -->|"Yes"| F["Keep generated exefs/main"]
    E -->|"No"| G{"Does output now match base semantics?"}
    G -->|"Yes"| H["Remove generated main and fall back to base"]
    G -->|"No"| I["Keep output and report unowned differences"]
```

This is also why an install reads current generated output when present. Starting from clean base every time would discard owners that are already installed in non-overlapping ranges.

## Dependencies

Bag Hook is required only by its slot-based dependents, currently Royal Candy and Starting Items. Other advanced editors are independent even when they share the generated executable file.

Related: [[Bag Hook]], [[ExeFS Patches]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
