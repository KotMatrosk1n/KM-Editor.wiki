# Marnie Wyndon Boosts

Marnie Wyndon Boosts changes the cheering outcomes in the three Wyndon battles against Eric in Sword and Shield. It appears below Fairy Gym Boosts in Advanced Editors and offers two answer choices for each battle.

## Use The Editor

1. Validate a Sword or Shield project and open **Advanced Editors > Marnie Wyndon Boosts**.
2. Start editing and choose one of the three battle tabs.
3. Select a supported outcome for either answer, then stage the changes.
4. Review and apply through **Changes**.
5. Use **Restore to Vanilla** to stage the original outcomes for all six answers.

There are 13 outcomes: no effect, or an increase or decrease of one or two stages for Attack plus Sp. Atk, Defense plus Sp. Def, or Speed. Arbitrary stat combinations and unrestricted stage values are not supported. Answer labels identify dialogue choices; the selected outcome controls the stat change.

## Original Outcomes

Both answers have the same original outcome within each battle:

| Battle | Original outcome | RomFS sequence |
| --- | --- | --- |
| 1 | Speed +2 | `bin/battle/waza/sequence/bk135.bseq` |
| 2 | Defense and Sp. Def +2 | `bin/battle/waza/sequence/bk136.bseq` |
| 3 | Attack and Sp. Atk +2 | `bin/battle/waza/sequence/bk137.bseq` |

For example, choose no effect for one answer in battle 1 while retaining Speed +2 for the other. Stage and Review should include only the changed answer. Dialogue text and the other battles keep their current values.

## Stored Values And Preservation

These are RomFS BSEQ edits, not executable patches. Each supported sequence contains one `SpecialQuizResult` command with a 24 byte payload at `0x1554`. The editor owns the first two eight byte answer pairs, covering 16 bytes. Each pair stores a little endian signed 32 bit effect ID and direction. The third pair, timing, text keys and unrelated bytes remain unchanged.

Effect 0 is no effect. Effects 1 and 2 select Attack plus Sp. Atk by one or two stages; 3 and 4 select Defense plus Sp. Def; 5 and 6 select Speed. Direction 0 is no effect, 1 increases and 2 decreases. Only coherent supported effect and direction pairs are accepted. Unsupported source lengths or command layouts block staging.

Applying or restoring outcomes preserves installed [60FPS timing](60FPS-Patch). Installing, reapplying or removing the supported timing patch preserves custom cheering outcomes. No ExeFS reservation is needed for this editor. [Mod Merger](Mod-Merger) treats each effect and direction pair as one outcome so conflict choices cannot splice incompatible halves.

Related: [Fairy Gym Boosts](Fairy-Gym-Boosts), [Changes and Apply](Changes-and-Apply), [Sword and Shield overview](Sword-and-Shield-Overview).
