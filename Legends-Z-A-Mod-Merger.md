# Mod Merger

This Legends Z-A page covers combining ordered Z-A RomFS mods from folders, zip files, or rar files.

It is separate from [[Mod Merger]] and [[Mod Merger|Scarlet-and-Violet-Mod-Merger]] because Z-A uses its own Trinity descriptor patching and output manifest.

## What It Shows

* Ordered mod source list.
* Source enable and disable state.
* Merge preview.
* Output file count and diagnostics.
* Apply state for the merger owned output.

## Supported Sources

* Mod folders.
* Folders that contain `romfs`.
* Zip archives.
* Rar archives.
* Archive entries that include a nested `romfs` path.

## Merge Behavior

```mermaid
flowchart LR
    A["Enabled sources"] --> B["Normalize RomFS paths"]
    B --> C{"Same file from multiple sources?"}
    C -->|No| D["Copy source file"]
    C -->|Yes| E{"Safe same length merge?"}
    E -->|Yes| F["Combine compatible byte edits"]
    E -->|No| G["Later source wins"]
    F --> H["Write output"]
    G --> H
    H --> I["Patch Trinity descriptor"]
```

If multiple enabled sources provide identical file bytes, KM Editor keeps one copy. If different sources change different same length byte ranges from vanilla, KM Editor can combine those changes. If the merge cannot be proven safe, the later enabled source wins.

## Apply Flow

Mod Merger stages and applies from its own page. The output preview, source priority, conflict behavior, and Trinity descriptor patch belong together, so this tool does not send loose rows to [[Changes and Apply]].

## What It Writes

* Loose RomFS files under the selected output root.
* A patched Z-A Trinity descriptor.
* A merger manifest so later apply runs can clean merger owned output safely.

## Notes

ExeFS content is not merged by this tool.

## When To Use This

* Combining multiple Z-A RomFS mods.
* Testing source priority without manually unpacking every archive.
* Writing loose output plus the Z-A descriptor patch in one reviewed tool flow.
