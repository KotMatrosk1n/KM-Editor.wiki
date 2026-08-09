# Mod Merger

The unprefixed Mod Merger page covers Sword and Shield RomFS folders. Scarlet and Violet and Legends Z-A use separate archive-aware merger pages.

## Before You Start

Validate a clean Base RomFS and a writable Output Root. Prepare two mod folders with their normal `romfs` structure. ExeFS content is ignored by this tool.

## How To Use It

1. Open **Tools > Mod Merger**.
2. Choose Mod Directory 1 and Mod Directory 2.
3. Select the files to include.
4. Choose Smart Merge, Mod 1 Priority, or Mod 2 Priority.
5. Stage the merge, resolve any overlaps, then apply.

## Three-Way Merge Model

Smart Merge compares each source with clean base before comparing the sources with each other:

```mermaid
flowchart TD
    A["Clean base file"] --> D["Three-way comparison"]
    B["Mod 1 file"] --> D
    C["Mod 2 file"] --> D
    D --> E["Only Mod 1 changed: take Mod 1"]
    D --> F["Only Mod 2 changed: take Mod 2"]
    D --> G["Both changed different data: combine"]
    D --> H["Both changed the same data differently: Needs Choice"]
```

For example, if Mod 1 changes one trainer record and Mod 2 changes a different trainer record in the same known file, Smart Merge can keep both. If both change the same trainer field to different values, you choose the winner. Priority modes skip that record-level decision for whole-file conflicts.

## Merge Modes

| Mode | Behavior |
| --- | --- |
| Smart Merge | Uses clean base as a third reference, combines non-overlapping changes, and asks when both mods changed the same data differently. |
| Mod 1 Priority | Writes Mod 1 for whole-file conflicts. |
| Mod 2 Priority | Writes Mod 2 for whole-file conflicts. |

Files selected from only one source are copied. For known trainer, party, Pokemon, item, and shop data, Smart Merge can describe record-level changes. Unknown files can still be safely combined when changed byte ranges do not overlap.

## Smart Merge Outcomes

| Outcome | Meaning | User action |
| --- | --- | --- |
| Unchanged | Both selected sources have the same bytes. | None. |
| Single source | Only one mod changed the base file, or the selected file exists in only one mod. | None; use or copy that source. |
| Safe merge | Both mods changed disjoint byte ranges in an unknown format. | None; combine both ranges. |
| Smart Merge | Known records or fields changed without conflict. | None; combine both described changes. |
| Needs Choice | Both mods changed the same field, byte range, or incompatible whole-file shape differently. | Choose Mod 1 or Mod 2 for that overlap. |
| Error | A selected file cannot be read or its clean base reference is missing. | Correct the input before staging again. |

Data-aware explanations cover trainer records, trainer party slots, Pokemon personal data, item records, and shop inventories. An unknown format is not treated as undecodable garbage: equal-length files can still use a byte-range merge when the changed ranges do not overlap.

### Byte-Level Example

```text
Base:  [0, 0, 0, 0]
Mod 1: [1, 0, 0, 0]
Mod 2: [0, 0, 2, 0]
Merged:[1, 0, 2, 0]
```

Smart Merge keeps both disjoint changes. If both mods changed byte 0 differently, that range would need a choice. Mod 1 Priority would write the complete Mod 1 file for a whole-file conflict; Mod 2 Priority would do the corresponding Mod 2 replacement.

## Output And Safety

Stage builds a preview without retaining full output buffers. Apply verifies expected size and hash, writes a temporary file, verifies it, and then moves it into Output Root. Unrelated output files remain untouched.

```mermaid
flowchart LR
    A["Reviewed file plan"] --> B["Build output bytes for this file"]
    B --> C["Verify expected length and SHA-256"]
    C --> D["Write and verify temporary file"]
    D --> E["Move into Output Root"]
    E --> F["Verify final length and hash"]
    F --> G["Release the file buffer"]
```

Stage retains the classification and expected identity, not every merged output buffer. Apply rebuilds one planned file for the write pass. A failed temporary write does not replace the existing target.

An unresolved overlap is not an error; it is a place where KM Editor needs you to choose which source wins.

## 60FPS Patch Overlap

Mod Merger ignores ExeFS but can replace a RomFS timing file owned by [[60FPS Patch]]. The stage preview warns for known managed overlaps. When KM's timing should win, merge first and reinstall 60FPS Patch afterward.

## Common Problems Or Limits

- **Base file missing:** Smart Merge cannot tell what either mod changed without clean base data.
- **File needs a whole-file choice:** its length or overlapping structure cannot be merged safely.
- **One mod disappeared in a conflict:** a priority mode intentionally chose the other whole file.
- **Executable changes were not merged:** ExeFS is outside this tool.

Related: [[60FPS Patch]], [[Project Setup]], [[Sword and Shield Troubleshooting]]
