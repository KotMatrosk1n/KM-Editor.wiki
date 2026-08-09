# Legends Z-A Mod Merger

Mod Merger combines ordered Z-A data mods from folders or supported archives. It handles RomFS/data content only; executable changes are outside this tool.

## Typical Workflow

1. Open **Mod Merger** and add each source folder or archive.
2. Put the sources in the priority order you want and disable anything that should be ignored.
3. Build the preview and inspect every conflict or skipped entry.
4. Apply the merged result only when the source order and conflict decisions are correct.
5. Keep the generated ownership manifest with the output for later refreshes or cleanup.

## Sources And Priority

Sources can be folders, folders containing a nested `romfs` directory, ZIP files, or RAR files. Disable a source to omit it without removing it. When two incompatible sources own the same file, the later enabled source has priority.

The preview distinguishes several cases:

* identical files are deduplicated;
* same length edits to separate byte ranges can be combined when a clean base comparison proves that safe;
* overlapping or structurally incompatible changes use source priority and produce conflict context;
* entries outside RomFS data and source descriptors are skipped.

Some smart comparisons need the **Pokemon Legends Z-A Support Folder**. Without it, the merger can still use source priority, and the preview explains when a proven merge is unavailable.

## Merge Decision Model

```mermaid
flowchart TD
    A["Two enabled sources target one file"] --> B{"Bytes identical?"}
    B -->|Yes| C["Deduplicate"]
    B -->|No| D{"Same length and clean base available?"}
    D -->|No| E["Later source wins with conflict context"]
    D -->|Yes| F{"Changed byte ranges are separate?"}
    F -->|Yes| G["Combine both edits"]
    F -->|No| E
```

For example, if Source A changes bytes 10 through 13 and Source B changes bytes 40 through 43 in the same-length file, a clean base comparison can prove that both edits are disjoint. If both sources change byte 12, the overlap is a priority conflict and the later enabled source wins.

This byte-range merge is used only when the clean comparison proves the file shape and ownership. A structural change, length change, missing base comparison, or overlapping range falls back to explicit source priority.

## Apply Behavior

Mod Merger has its own preview and apply flow. Its result follows the Standalone layout: loose data under `romfs`, a descriptor for the final merged output, and an ownership manifest. It does not use the normal Changes page or the Output for Trinity actions.

On a later apply, the manifest lets KM Editor remove files that are still merger owned and unchanged without deleting unrelated output.

Always review source order and conflicts before applying. Do not copy an older descriptor over the generated result by hand, and do not mix another tool's files into the same managed output without reviewing ownership.

The merger does not use the normal Changes page because its plan owns a complete merged output set rather than individual editor fields. It also does not merge executable changes. If a source includes executable content, handle that content through its documented installation path instead of assuming Mod Merger included it.

See also: [[Z-A Overview|Legends-Z-A-Overview]] and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
