# Scarlet And Violet Mod Merger

The S/V Mod Merger combines enabled RomFS mod sources into one reviewed Standalone output. It understands Scarlet and Violet archive ownership and creates the descriptor needed for loose overrides.

Add the sources, order them from lowest to highest fallback priority, preview the result, then apply to a dedicated Output Root. Preview diagnostics tell you whether each conflict was identical, safely combined, or resolved by later-source priority.

```mermaid
flowchart LR
    A["Folders and archives"] --> B["Normalize nested romfs paths"]
    B --> C["Apply enabled sources in displayed order"]
    C --> D{"Same output path?"}
    D -->|No| E["Keep file"]
    D -->|Yes| F["Compare bytes and clean base when available"]
    F --> G["Keep identical bytes"]
    F --> H["Combine proven non-overlapping edits"]
    F --> I["Otherwise later source wins"]
    E --> J["Write loose RomFS, descriptor, and manifest"]
    G --> J
    H --> J
    I --> J
```

## Accepted Sources

Sources may be:

- Mod folders.
- Folders that contain a nested `romfs` directory.
- Zip or rar archives.
- Archives whose usable files begin inside a nested `romfs` directory.

Paths are normalized to RomFS relative form. Package metadata, unsafe traversal paths, and source copies of `romfs/arc/data.trpfd` are not treated as normal merge files.

## Priority And Conflicts

Enabled sources are applied in the displayed order. If one file appears in more than one source:

- Identical bytes are kept once.
- Compatible changes to different byte ranges can be combined when both files have the same length and a clean base comparison proves the merge.
- If a smart merge cannot be proven safe, the later enabled source wins and diagnostics explain the fallback.

Moving a source later therefore raises its fallback priority. A successful preview is still worth reading, especially for packed files or mods built from different game updates.

### Byte-Level Example

Assume the clean file is four bytes long:

```text
Clean:    00 00 00 00
Source A: AA 00 00 00
Source B: 00 00 00 BB
```

The files have the same length, and clean-base comparison proves that A changes byte 1 while B changes byte 4. The merged result can therefore be:

```text
Result:   AA 00 00 BB
```

If both sources changed byte 1 to different values, their edits would overlap. The later enabled source would win because both byte values cannot occupy the same position. If the clean comparison is unavailable, KM Editor also uses deterministic later-source priority instead of claiming a smart merge it cannot prove.

## Output Ownership

Apply writes:

- Loose files under the selected `romfs` output.
- A patched Scarlet and Violet `romfs/arc/data.trpfd` descriptor.
- `.km/sv-mod-merger-manifest.json`, which records files owned by the merger.

The manifest lets later runs remove stale merger-owned files without deleting unrelated output. The source descriptor is skipped because KM Editor creates one that matches the final merged loose files.

The merger does not combine ExeFS content. Advanced executable edits use their own pages and ownership checks.

Preview and apply remain inside the Mod Merger page. Source ordering, conflict resolution, descriptor creation, and manifest ownership are reviewed as one merge operation rather than becoming unrelated rows in [[Changes and Apply]].

## A Safe Merge Pass

1. Add sources and disable anything not intended for this output.
2. Order them from lowest to highest fallback priority.
3. Preview the merge and read every conflict diagnostic.
4. Apply to a dedicated output folder.
5. Test that output before combining it with unrelated manual files.

If packed base comparisons are unavailable, KM Editor can still use deterministic later-source priority, but it cannot claim a byte-level smart merge for those conflicts.
