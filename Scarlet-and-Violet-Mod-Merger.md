# Scarlet And Violet Mod Merger

Use [Mod Merger](Mod-Merger) to combine Scarlet or Violet mods from folders, ZIP, RAR or 7z archives. Basic compares supplied mods without a game dump. Advanced uses matching original files to distinguish independent changes from unchanged data. Select the exact edition when discovery identifies only the family.

## Workflow And Choices

Add the sources, confirm any optional packages, choose Basic or Advanced and the output layout, then review. Conflicting supported fields require explicit choices; source order does not silently select a winner. Review again after changing a choice or source. Export writes only a current reviewed result.

Pokemon, moves, items, trainers, encounters, shops and other supported tables can merge structurally. Species and form stay together; encounter minimum and maximum levels must remain ordered. Unsupported layouts, textures, audio and models use complete file choices. See the shared guide for executable patches and all format limits.

## Archive And Descriptor Ownership

Standalone output must pair loose replacements with compatible descriptor data. Basic can use a descriptor supplied by the mods; Advanced can use the original dump. Packed Trinity containers and their descriptors stay paired, and conflicting packed packages can require a complete package choice. Packed Trinity inputs currently require Standalone output. Unnamed packed members cannot become named loose files without a recoverable path.

Trinity Mod Manager and Bypass are also available for supported loose inputs. Bypass requires a compatible bypass installed separately. Loose RomFS files alone do not prove a source's intended installation layout; inspect the detection details and use an override when needed.

For example, two supported personal tables that change different fields can combine in Advanced. Two conflicting packed containers may instead need a package choice even if each package contains otherwise supported tables. Inventory coverage is not a promise of structural merging for every member.

## Output And Recovery

Choose a destination separate from every source and the original dump. Changing layouts or removing packages cleans up only reviewed, unchanged files previously written by the merger. Unrelated output is preserved; conflicting unowned files block export. Use **Output safety and recovery** for that destination to inspect history and checkpoints, then review again before another export.

Related: [Mod Merger](Mod-Merger), [Package manifests](Mod-Package-Manifests), [Scarlet and Violet overview](Scarlet-and-Violet-Overview).
