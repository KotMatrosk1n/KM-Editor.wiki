# Fix AI Flags

Fix AI Flags reviews Sword and Shield trainers whose selected AI bits may reflect an older switching label mismatch. It proposes a specific repair and stages only the trainers you approve. Loading a project never applies this conversion automatically.

## How To Use It

1. Open **Tools > Fix AI Flags** in a validated Sword or Shield project.
2. Review each candidate's current, proposed and base flags. Search by displayed name or trainer ID, and use the filters to inspect candidates or prior repairs.
3. Start editing, select the intended trainers or all visible candidates, and confirm the proposed change. A batch supports up to 512 trainers.
4. If custom AI scripts are detected, review and acknowledge that context before staging.
5. Stage the selection, then review and apply it in [Changes and Apply](Changes-and-Apply).

A candidate is a reason to inspect intent, not proof that a trainer is broken or came from a particular editor. Leave it unchanged when Fire Gym Rival was intentional.

## What The Repair Changes

The native mask contains thirteen known bits. Move evaluation uses bits 0 through 9, item evaluation uses bits 10 and 11, and switching uses bit 12. In particular:

| Bit | Mask | Native meaning |
| --- | --- | --- |
| 6 | `0x0040` | Fire Gym Rival |
| 9 | `0x0200` | Opening Turn Strategy |
| 10 | `0x0400` | Use Items |
| 12 | `0x1000` | Switch Pokemon |

Older labels can suggest that bit 6 controls switching. It actually selects `btl_ai_honoo_gym_rival.amx`; switching selects `btl_ai_pokechange.amx` through bit 12. The original Fire Gym Rival routine makes no move score changes, but a mod can replace that script.

A candidate has bit 6 enabled and bit 12 disabled. The reviewed repair performs:

```text
new flags = (old flags & ~0x0040) | 0x1000
```

For example, `0x0041` becomes `0x1001`: Basic stays enabled, Fire Gym Rival is cleared and Switch Pokemon is enabled. Every other known flag and unknown upper bit is preserved. A trainer with both bits already enabled is not automatically reduced to one.

## Ownership And Repeated Repairs

The tool stages ordinary trainer `aiFlags` edits against `romfs/bin/trainer/trainer_data/`. It does not rewrite AI scripts, party files or the executable. Existing staged AI edits on the same trainer must be applied or removed first; other trainer fields can remain pending.

Review fingerprints bind each trainer and the relevant script context. Changed files require a fresh review. Successful output records the repair so the tool can show previously fixed trainers and whether they changed afterward. Reapplying a candidate that was fixed before requires explicit acknowledgment; a current correctly repaired trainer produces no further repair.

Enabling a routine does not force an action. Switching still depends on the battle allowing it and on an available party member; item use depends on usable items and the game logic. Custom scripts or executable changes can alter those assumptions.

Related: [Trainers Editor](Trainers-Editor), [History](History), [Sword and Shield Troubleshooting](Sword-and-Shield-Troubleshooting).
