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

## Output And Safety

The editor changes only known answer slots in six Fairy Gym BSEQ files. It does not edit save data or `exefs/main`. **Restore to Vanilla** stages the original outcome for every mapped answer while preserving unrelated script data.

## Common Problems Or Limits

- **An arbitrary stat combination is unavailable:** the editor supports only verified existing command shapes.
- **The quiz behaves like vanilla:** confirm the generated BSEQ files are loading.
- **Staging is blocked:** a required file is missing or the mapped answer slot was changed to an unknown shape.

Related: [[Trainers Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
