# Hook Architecture

KM Editor's hook editors are built around one rule: every editor must know which bytes or slots it owns before it writes, updates, or uninstalls anything. This matters because the hook stack touches two high-risk surfaces:

- `romfs/bin/script/amx/main_event_0020.amx`, the Bag-event AMX script used for startup item grants.
- `exefs/main`, the main executable NSO used by Catch Cap and Royal Candy executable hooks.

The hook editors are:

- [[Bag Hook]]: shared startup item grant hook and slot bank.
- [[Catch Cap Editor]]: independent ExeFS hook for badge-level catch caps.
- [[Royal Candy]]: Bag Hook slot 1 plus Royal Candy RomFS and ExeFS edits.
- [[Starting Items]]: Bag Hook slots 2-20.

## Why The Architecture Exists

Older single-purpose patches often assume they are the only patch touching a file. That is fragile once multiple mods share `exefs/main` or the same startup script. KM Editor avoids that by separating identity, ownership, and payload:

- Identity tells KM Editor whether a known hook is installed.
- Ownership tells KM Editor which bytes or slots belong to which feature.
- Payload tells KM Editor which small part of that owned region can change, such as a Catch Cap table byte or a Bag Hook slot item id.

This lets one editor uninstall itself without deleting another editor's output from the same file.

## File Ownership Model

### Bag-event AMX

Bag Hook owns the shared grant route in:

`romfs/bin/script/amx/main_event_0020.amx`

Bag Hook installs the shared V2 slot bank. Starting Items and Royal Candy do not install their own separate startup hooks. They claim payload inside Bag Hook's slot bank:

- Slot 1: Royal Candy only.
- Slots 2-20: Starting Items only.

The executable Bag Hook procedure contains only executable AMX cells: the procedure header, 20 slot records, and the return trailer. Bag Hook's V2 identity marker is stored in AMX data, not in the code section, so the script VM never interprets marker bytes as instructions.

If Bag Hook is uninstalled, KM Editor removes the Bag Hook output and also removes the dependent Royal Candy and Starting Items outputs that require it.

### ExeFS main

Catch Cap and Royal Candy share the same file path:

`exefs/main`

They do not share byte ranges. The reserved-region ledger records each known owner and range. Uninstall flows restore only the owner-specific regions from the clean base executable, then decide whether the generated `exefs/main` should remain:

- If another independent ExeFS hook is still installed, keep the generated `exefs/main`.
- If no independent ExeFS hook remains and the restored file matches base behavior, delete the generated `exefs/main` so LayeredFS falls back to base.

## Reserved Region Ledger

The ledger is the internal map KM Editor uses to prevent accidental overlap. It distinguishes:

- `owns-file`: Bag Hook owns the generated AMX hook file.
- `payload-only`: another editor may change payload inside a known owned structure.
- `do-not-overwrite`: the region identifies or controls a hook and must not be overwritten by other editors.
- `do-not-allocate`: the region is reserved as code cave space and must not be used by another hook allocator.

Important `exefs/main` families:

| Owner | Purpose | Region family |
| --- | --- | --- |
| Catch Cap | Badge catch-cap hook, table, marker, return path, and fixed caves | `main.text+0x013A....` |
| Royal Candy | Item route, EXP candy route, quantity, bag UI, use/decrement behavior | `main.text+0x0074....`, `0x0075....`, `0x007B....`, `0x007D....` |
| Royal Candy with Story Limits | Story-cap gates and quantity clamp branches | additional `0x007B....` anchors |

Royal Candy and Royal Candy with Story Limits are treated as the same feature family because the story-limit variant extends the base Royal Candy behavior. Catch Cap is a separate feature family and must not overlap Royal Candy ranges.

## Dependency Rules

| Editor | Requires Bag Hook | Uses AMX | Uses ExeFS | Independent of Royal Candy |
| --- | --- | --- | --- | --- |
| Bag Hook | No | Yes | No | Yes |
| Catch Cap Editor | No | No | Yes | Yes |
| Royal Candy | Yes | Slot 1 | Yes | No, it is its own Royal Candy family |
| Starting Items | Yes | Slots 2-20 | No | Yes |

If Royal Candy or Starting Items are staged without Bag Hook installed, KM Editor blocks staging and explains that Bag Hook must be installed first. Catch Cap does not need Bag Hook.

If Bag Hook is installed with an older code-section marker layout, KM Editor treats it as repairable. Bag Hook repair, Royal Candy apply, or Starting Items apply migrates the marker into AMX data before any slot payload is written.

## Safe Uninstall Principles

Uninstall is intentionally specific:

- Bag Hook uninstall removes Bag Hook and dependent Royal Candy/Starting Items output, but preserves Catch Cap ExeFS when present.
- Royal Candy uninstall clears only Bag Hook slot 1 and restores only Royal Candy-owned ExeFS regions, preserving Starting Items and Catch Cap.
- Catch Cap uninstall restores only Catch Cap-owned ExeFS regions, preserving Royal Candy, Bag Hook, and Starting Items.
- Starting Items are removed by clearing selected slots 2-20 and applying the slot update; slot 1 is never touched by Starting Items.

The result is less exciting than a blind delete, which is precisely the point.
