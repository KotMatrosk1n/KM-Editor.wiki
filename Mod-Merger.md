# Mod Merger

Mod Merger combines two RomFS mod folders into one LayeredFS output root. It is built for the common situation where two mods touch some of the same files, but not always the same data inside those files.

This page covers the Sword and Shield Mod Merger. Scarlet and Violet and Pokemon Legends Z-A use their own folder or archive mod merger flows so Trinity archive behavior stays separate from Sword and Shield byte and table merging.

The short version: pick Mod Directory 1, pick Mod Directory 2, select matching RomFS files, choose a merge mode, Stage Merge, resolve anything that needs a choice, then Apply. KM Editor uses the clean base RomFS as the reference point, so it can tell what each mod changed instead of only comparing the two mod files to each other.

Mod Merger has its own stage and apply flow. It does not edit the clean base RomFS, and it does not write anything until Apply.

## Basic Flow

```mermaid
flowchart LR
    A["Clean base RomFS"] --> D{"Compare selected matching files"}
    B["Mod Directory 1"] --> D
    C["Mod Directory 2"] --> D
    D --> E["Stage preview"]
    E --> F{"Any choices needed?"}
    F -->|No| G["Apply"]
    F -->|Yes| H["Pick Mod 1 or Mod 2 for each overlap"]
    H --> G
    G --> I["Merged RomFS files in Output Root"]
```

Only selected RomFS files are considered. If a selected file exists in both mod directories, KM Editor merges it. If a selected file exists in only one mod directory, KM Editor copies that file into the output and labels it as a Single source copy. This applies to files that exist only in Mod Directory 1 and files that exist only in Mod Directory 2, so a selected file is not left behind just because there is no merge counterpart. ExeFS content is ignored by Mod Merger.

## Merge Modes

| Mode | Plain meaning | Best for | What gets written |
| --- | --- | --- | --- |
| Smart Merge | Combine compatible edits and ask only when both mods changed the same thing differently. | Most data-based mods, especially when you want to keep both mods where possible. | A merged file built from the clean base plus compatible changes from both mods, with user choices inserted for overlaps. |
| Mod 1 Priority | Mod Directory 1 wins whole-file conflicts. | Quick packs where Mod 1 is the main mod and Mod 2 is optional. | If both mods changed a selected file, the whole Mod Directory 1 file is written. |
| Mod 2 Priority | Mod Directory 2 wins whole-file conflicts. | Quick packs where Mod 2 is the main mod and Mod 1 is optional. | If both mods changed a selected file, the whole Mod Directory 2 file is written. |

Replacement modes still keep easy cases simple. If both mods have the same file bytes, KM treats the file as unchanged between the two mods. If only one mod changed the file from vanilla, KM uses the changed file. Priority only matters once both mods changed the same selected file differently.

## How Smart Merge Works

Smart Merge compares three versions of each selected file:

1. The clean base RomFS file.
2. The file from Mod Directory 1.
3. The file from Mod Directory 2.

Then it classifies the result.

```mermaid
flowchart TB
    A["Selected matching RomFS file"] --> B{"Base file exists?"}
    B -->|No| C["Error: missing vanilla file"]
    B -->|Yes| D{"Mods have identical bytes?"}
    D -->|Yes| E["Ready: same file contents"]
    D -->|No| F{"Only one mod changed from base?"}
    F -->|Yes| G["Ready: use the changed mod file"]
    F -->|No| H{"File lengths changed?"}
    H -->|Yes| I["Needs choice: pick one whole file"]
    H -->|No| J{"Changed ranges overlap?"}
    J -->|No| K["Ready: combine both sets of changes"]
    J -->|Yes| L["Needs choice: pick Mod 1 or Mod 2 for each overlap"]
    L --> M["Ready after choices are resolved"]
```

The important trick is the clean base file. If Mod 1 changes byte range A and Mod 2 changes byte range B, KM can keep both. If both mods change the same range to different values, KM stops and asks which source should win for that overlap.

## Smart Merge Outcomes

| Outcome | What it means | User action |
| --- | --- | --- |
| Unchanged | Both mods selected the same file bytes. | None. The shared file is ready. |
| Single source | Only one mod changed the file from vanilla. | None. KM uses the changed file. |
| Safe merge | Both mods changed different byte ranges in a file type KM cannot name yet. | None. KM combines the non-overlapping byte changes. |
| Smart Merge | Both mods changed different known data fields or records. | None. KM combines them and names the changed data where it can. |
| Needs choice | Both mods changed the same value, byte range, or whole file differently. | Open Overlaps and choose Mod 1 or Mod 2 for each conflict. |
| Error | KM cannot read the selected file or cannot find the matching clean base RomFS file. | Fix the project paths or file access, then stage again. |

## Data-Aware Explanations

Smart Merge can inspect some Sword and Shield data families well enough to use friendlier labels in the preview. Current data-aware families include:

| File family | Example explanation |
| --- | --- |
| Trainer data | Trainer class, battle type, money, AI, item, or similar trainer fields. |
| Trainer party data | Trainer party slot species, held item, move, ability, nature, IV, EV, or level fields. |
| Pokemon personal data | Pokemon personal record changes. |
| Item data | Item table changes. |
| Shop data | Shop table changes. |

For other RomFS files, KM Editor still compares bytes safely. It just describes unknown files as byte ranges instead of pretending it understands the internal format. A safe byte merge is still useful; it means the two mods changed different places in the file.

## 60FPS Patch Overlaps

Mod Merger ignores ExeFS content. It does not merge another mod's `exefs/main` into KM Editor's generated executable output.

The [[60FPS Patch]] also owns RomFS timing output in:

```text
romfs/bin/battle/waza/sequence/{eg,es,et,ew}*.bseq
romfs/bin/battle/waza/sequence/ee316.bseq
romfs/bin/battle/waza/sequence/ee326.bseq
romfs/bin/battle/waza/sequence/ee328.bseq
romfs/bin/battle/waza/sequence/ee004.bseq
romfs/bin/battle/waza/sequence/ee004_g.bseq
romfs/bin/battle/waza/sequence/ee005.bseq
romfs/bin/battle/waza/sequence/ee005_g.bseq
romfs/bin/battle/waza/sequence/ee006.bseq
romfs/bin/battle/waza/sequence/ee006_g.bseq
romfs/bin/battle/waza/sequence/ee411.bseq
romfs/bin/battle/waza/sequence/ee412.bseq
romfs/bin/battle/waza/sequence/ee502.bseq
romfs/bin/battle/waza/camera/**/*.gfbcama
romfs/bin/battle/waza/model/anm/ee006_kinomi.gfbanm
romfs/bin/battle/waza/model/anm/ew752_kinomi.gfbanm
romfs/bin/appli/battle/bin/battle_*.arc
romfs/bin/demo/sequence/d010.bseq
romfs/bin/battle/waza/sequence/d230.bseq
romfs/bin/archive/demo/share/anime/a_pl0110.gfpak
romfs/bin/archive/field/model/unit_obj_pc_recovery01.gfpak
```

The battle camera entry excludes the `ballthrow`, `eg_ball`, `eg_hokaku`, `eg_land`, and `hokaku` camera folders. The battle UI entry applies only to supported archives that contain key select BFLAN animations.

If selected merge files overlap that managed set, Stage shows a warning. Known byte diffs in those files are labeled as `60FPS Patch ROMFS diff` so the overlap is visible before Apply.

Applying a merge can replace the 60FPS timing overlay for those files. If KM Editor's 60FPS timing should win, apply the merge first and reinstall 60FPS Patch afterward.

## Replacement Mode Flow

Mod 1 Priority and Mod 2 Priority are intentionally simpler than Smart Merge.

```mermaid
flowchart TB
    A["Selected matching RomFS file"] --> B{"Both mods changed it differently?"}
    B -->|No| C["Use identical file or the only changed source"]
    B -->|Yes| D{"Which priority mode is active?"}
    D -->|Mod 1 Priority| E["Write the whole Mod Directory 1 file"]
    D -->|Mod 2 Priority| F["Write the whole Mod Directory 2 file"]
```

These modes do not try to combine fields inside a conflicted file. They are predictable, which is sometimes exactly what you want. The tradeoff is that the priority mod can overwrite compatible edits from the other mod in that same file.

## Example

Base file:

```text
[0, 0, 0, 0]
```

Mod Directory 1:

```text
[1, 0, 0, 0]
```

Mod Directory 2:

```text
[0, 0, 2, 0]
```

Smart Merge writes:

```text
[1, 0, 2, 0]
```

The two mods changed different positions, so both changes fit. With Mod 1 Priority, KM writes `[1, 0, 0, 0]`. With Mod 2 Priority, KM writes `[0, 0, 2, 0]`.

If both mods changed the same position differently, Smart Merge asks for a choice. Replacement mode skips the question and writes the priority mod's whole file.

## Apply Safety

Apply writes merged files under the Output Root and preserves their `romfs` folder structure. Unrelated output files are left alone.

```mermaid
flowchart LR
    A["Build merge plan"] --> B["Check one output per file"]
    B --> C["Check planned byte length"]
    C --> D["Check planned SHA-256"]
    D --> E["Write temporary file"]
    E --> F["Verify temporary file"]
    F --> G["Move into Output Root"]
    G --> H["Verify final file"]
    H --> I["Clear planned bytes from memory"]
```

Stage preview does not keep output byte buffers. Apply builds the planned output bytes only for the write pass, records the expected length and SHA-256, verifies the plan before writing, verifies the temporary file, verifies the final output file, and clears the planned byte buffer after each write attempt.

If a write fails, KM tries to remove the temporary file and reports a diagnostic instead of silently treating the merge as successful. That is not glamorous, but it is the kind of boring you want near binary files.

## Good Habits

- Use Smart Merge first when you want both mods preserved where possible.
- Use Mod 1 Priority or Mod 2 Priority when one mod should clearly win entire-file conflicts.
- Read the Stage preview before Apply.
- Treat Needs choice as normal, not scary. It means KM found a place where guessing would be rude.
- Keep a clean base RomFS selected in [[Project Setup]]. Without the base file, KM cannot tell what each mod changed.
