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

## Merge Modes

| Mode | Behavior |
| --- | --- |
| Smart Merge | Uses clean base as a third reference, combines non-overlapping changes, and asks when both mods changed the same data differently. |
| Mod 1 Priority | Writes Mod 1 for whole-file conflicts. |
| Mod 2 Priority | Writes Mod 2 for whole-file conflicts. |

Files selected from only one source are copied. For known trainer, party, Pokemon, item, and shop data, Smart Merge can describe record-level changes. Unknown files can still be safely combined when changed byte ranges do not overlap.

## Output And Safety

Stage builds a preview without retaining full output buffers. Apply verifies expected size and hash, writes a temporary file, verifies it, and then moves it into Output Root. Unrelated output files remain untouched.

An unresolved overlap is not an error; it is a place where KM Editor needs you to choose which source wins.

## 60FPS Patch Overlap

Mod Merger ignores ExeFS but can replace a RomFS timing file owned by [[60FPS Patch]]. The stage preview warns for known managed overlaps. When KM's timing should win, merge first and reinstall 60FPS Patch afterward.

## Common Problems Or Limits

- **Base file missing:** Smart Merge cannot tell what either mod changed without clean base data.
- **File needs a whole-file choice:** its length or overlapping structure cannot be merged safely.
- **One mod disappeared in a conflict:** a priority mode intentionally chose the other whole file.
- **Executable changes were not merged:** ExeFS is outside this tool.

Related: [[60FPS Patch]], [[Project Setup]], [[Sword and Shield Troubleshooting]]
