# Scarlet And Violet Mod Merger

The S/V Mod Merger combines enabled RomFS mod sources into one reviewed Standalone output. It understands Scarlet and Violet archive ownership and creates the descriptor needed for loose overrides.

## Accepted Sources

Sources may be:

* Mod folders.
* Folders that contain a nested `romfs` directory.
* Zip or rar archives.
* Archives whose usable files begin inside a nested `romfs` directory.

Paths are normalized to RomFS relative form. Package metadata, unsafe traversal paths, and source copies of `romfs/arc/data.trpfd` are not treated as normal merge files.

## Priority And Conflicts

Enabled sources are applied in the displayed order. If one file appears in more than one source:

* Identical bytes are kept once.
* Compatible changes to different byte ranges can be combined when both files have the same length and a clean base comparison proves the merge.
* If a smart merge cannot be proven safe, the later enabled source wins and diagnostics explain the fallback.

Moving a source later therefore raises its fallback priority. A successful preview is still worth reading, especially for packed files or mods built from different game updates.

## Output Ownership

Apply writes:

* Loose files under the selected `romfs` output.
* A patched Scarlet and Violet `romfs/arc/data.trpfd` descriptor.
* `.km/sv-mod-merger-manifest.json`, which records files owned by the merger.

The manifest lets later runs remove stale merger owned files without deleting unrelated output. The source descriptor is skipped because KM Editor creates one that matches the final merged loose files.

The merger does not combine ExeFS content. Advanced executable edits use their own pages and ownership checks.

## A Safe Merge Pass

1. Add sources and disable anything not intended for this output.
2. Order them from lowest to highest fallback priority.
3. Preview the merge and read every conflict diagnostic.
4. Apply to a dedicated output folder.
5. Test that output before combining it with unrelated manual files.

If packed base comparisons are unavailable, KM Editor can still use deterministic later source priority, but it cannot claim a byte level smart merge for those conflicts.
