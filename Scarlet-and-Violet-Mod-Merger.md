# Mod Merger

This Scarlet and Violet page covers the tool for combining multiple RomFS mods into one LayeredFS output. In the app, the tool appears as `S/V Mod Merger` after selecting Scarlet or Violet.

It is separate from [[Mod Merger]] because Scarlet and Violet mods use Trinity archives and need a patched archive descriptor when loose files override files that normally live inside the archive.

## What It Shows

* A mod source list.
* Source enable and disable state.
* Move up and move down controls for priority.
* Remove controls for sources that should not be included.
* Merge preview and diagnostics before output is written.

## Supported Sources

* Mod folders.
* Folders that contain `romfs`.
* Zip archives.
* Rar archives.
* Archive entries that include a nested `romfs` path.

## Merge Behavior

```mermaid
flowchart LR
    A["Enabled mod sources"] --> B["Normalize RomFS paths"]
    B --> C{"Same file from multiple mods?"}
    C -->|No| D["Copy source file"]
    C -->|Yes| E{"Smart merge possible?"}
    E -->|Yes| F["Combine compatible byte edits"]
    E -->|No| G["Later source wins"]
    F --> H["Write LayeredFS output"]
    G --> H
    H --> I["Patch Trinity descriptor"]
```

If multiple enabled mods provide identical file bytes, KM Editor keeps one copy. If different mods change different same length byte ranges from vanilla, KM Editor can combine those changes. If the merge cannot be proven safe, the later enabled source in the mod order wins.

Moving a mod down increases its fallback priority because later sources win unresolved conflicts.

## Apply Flow

Mod Merger stages and applies from its own page. The output preview is part of the tool flow because source order, duplicate files, and descriptor patching need to stay together instead of becoming loose rows on [[Changes and Apply]].

## What It Writes

* Loose RomFS files under the selected output root.
* A patched Scarlet and Violet Trinity descriptor so the game reads the loose override files.
* A merger manifest so later apply runs can clean merger owned output safely.

## When To Use This

* Combining multiple Scarlet and Violet RomFS mods.
* Testing priority order without manually unpacking every mod.
* Keeping archive and folder sources in one reviewed apply flow.

## Notes

The tool skips package metadata and source archive descriptors. KM Editor writes its own patched descriptor after the merge.

ExeFS content is not merged by this tool.
