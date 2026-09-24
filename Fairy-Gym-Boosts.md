# Fairy Gym Boosts

Fairy Gym Boosts changes the supported stat outcomes attached to quiz answers during the Ballonlea gym challenge and Opal battle.

## Before You Start

Validate a writable Sword or Shield project. The editor expects the known quiz battle-sequence files and blocks ambiguous script shapes.

## How To Use It

1. Open **Advanced Editors > Fairy Gym Boosts**.
2. Choose Annette, Teresa, Theodora, or Opal.
3. Select an answer and choose a supported outcome.
4. Stage, review, and apply inside the editor.

Supported outcomes are no effect; Attack plus Sp. Atk up or down by one or two stages; Defense plus Sp. Def up or down by one or two stages; and Speed up or down by one or two stages.

The displayed right-answer and wrong-answer labels describe vanilla dialogue. They do not prevent you from assigning a different supported outcome.

## Example

You can make one of Opal's normally wrong answers lower Speed by two stages while leaving its dialogue unchanged. The label still tells you how the original quiz treats the answer; the staged outcome controls the supported battle-sequence command at that answer slot.

## Technical Details

An answer is not stored as an arbitrary list of stat operations. It points to a known command shape in one of the six mapped BSEQ files. The editor substitutes only another verified shape, which is why paired Attack and Sp. Atk outcomes are offered together and unsupported mixtures are not.

## BSEQ Ownership

| Owner | Trainer ID | Managed BSEQ files |
| --- | ---: | --- |
| Annette | `113` | `romfs/bin/battle/waza/sequence/bk143.bseq` |
| Teresa | `114` | `romfs/bin/battle/waza/sequence/bk144.bseq` |
| Theodora | `115` | `romfs/bin/battle/waza/sequence/bk145.bseq` |
| Opal | `108` | `bk171.bseq`, `bk173.bseq`, and `bk174.bseq` in the same sequence folder |

Each file is expected to be `0x4A10` bytes and contain one supported quiz-result command with its payload at file offset `0x1550`. The editor owns the first two eight-byte answer slots at `0x1550..0x155F`. Each slot stores two little-endian 32-bit values: an effect preset ID and a result value.

Effect ID `0` means no effect. IDs `1` and `2` mean the Attack plus Sp. Atk group at magnitude 1 or 2, IDs `3` and `4` mean the Defense plus Sp. Def group at magnitude 1 or 2, and IDs `5` and `6` mean Speed at magnitude 1 or 2. The result value is `0` for no effect, `1` for increase, or `2` for decrease. Staging changes only the selected eight-byte slot and requires the output length to remain unchanged.

## Output And Safety

The editor changes only known answer slots in six Fairy Gym BSEQ files. It does not edit save data or `exefs/main`. **Restore to Vanilla** stages the original outcome for every mapped answer while preserving unrelated script data.

## Common Problems Or Limits

- **An arbitrary stat combination is unavailable:** the editor supports only verified existing command shapes.
- **The quiz behaves like vanilla:** confirm the generated BSEQ files are loading.
- **Staging is blocked:** a required file is missing or the mapped answer slot was changed to an unknown shape.

Related: [[Trainers Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]

## Timing And Merge Compatibility

Applying or restoring answer outcomes preserves installed 60FPS timing. Installing or removing the supported timing patch preserves custom answer outcomes. Mod Merger treats an answer's effect and direction as one coherent choice. See [Marnie Wyndon Boosts](Marnie-Wyndon-Boosts) for the separate Wyndon cheering editor.
