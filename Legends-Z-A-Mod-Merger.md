# Legends Z-A Mod Merger

Mod Merger combines ordered Z-A data mods from folders or supported archives. It handles RomFS/data content only; executable changes are outside this tool.

## Sources And Priority

Sources can be folders, folders containing a nested `romfs` directory, ZIP files, or RAR files. Disable a source to omit it without removing it. When two incompatible sources own the same file, the later enabled source has priority.

The preview distinguishes several cases:

* identical files are deduplicated;
* same length edits to separate byte ranges can be combined when a clean base comparison proves that safe;
* overlapping or structurally incompatible changes use source priority and produce conflict context;
* entries outside RomFS data and source descriptors are skipped.

Some smart comparisons need the **Pokemon Legends Z-A Support Folder**. Without it, the merger can still use source priority, and the preview explains when a proven merge is unavailable.

## Apply Behavior

Mod Merger has its own preview and apply flow. Its result follows the Standalone layout: loose data under `romfs`, a descriptor for the final merged output, and an ownership manifest. It does not use the normal Changes page or the Output for Trinity actions.

On a later apply, the manifest lets KM Editor remove files that are still merger owned and unchanged without deleting unrelated output.

Always review source order and conflicts before applying. Do not copy an older descriptor over the generated result by hand, and do not mix another tool's files into the same managed output without reviewing ownership.

See also: [[Z-A Overview|Legends-Z-A-Overview]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
