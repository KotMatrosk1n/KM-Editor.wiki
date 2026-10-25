# Legends Arceus Troubleshooting

Start with the first relevant message in Diagnostics. A protected field, missing support runtime, stale output plan, and unsupported source layout require different actions.

## Setup And Loading

| Symptom | Check |
| --- | --- |
| Project does not validate | Use matching PLA 1.1.1 Base RomFS and Base ExeFS, including the supported main executable, with a separate Output Root |
| Loose tables work but encounters or weather do not | Configure PLA compression support containing `oo2core_8_win64.dll` |
| Models are listed but a selected preview cannot prepare | Check compression support and the selected Pokemon archive |
| A Text name differs from another editor | Check message language, output precedence, and staged Text changes |
| Cache preparation fails | Read its diagnostic, repair the source or support path, then retry or clear disposable cache |
| Older instructions mention Analysis Tools | Those screens were removed in 2.6.8; ordinary editors, supported record inspection, and game data caches remain available |

Do not replace a whole source directory to work around one diagnostic. Keep the Base files clean and correct the specific missing or incompatible input.

## Protected Records

PLA preserves story conditions, special species and roles, event membership, resource links, and unsupported fields. A record can remain inspectable even when some or all controls are protected. Row clipboard actions do not bypass destination restrictions.

Gift and static encounter identities remain fixed. Full starter replacement, quests, arbitrary scripts, and special boss authoring are not available. See [Trainers and event records](Legends-Arceus-Trainers-Editor).

## Review And Output

If a source or output file changes after Review, review the current pending session again. Missing generated output can be recreated from valid current Base data. History does not automatically replay every deleted old edit.

PLA uses standalone output. Trinity output modes and Mod Merger are not available for PLA. Archive writers preserve unknown data and older payload bytes, so repeated edits may reach the 64 MiB field archive limit; do not bypass it by deleting unknown members.

Type Chart requires compatible protected executable code as well as the supported build identity. Unsupported code growth or modified consumers can block it even if ordinary loose editors remain usable.

## Preview Limits

Pokemon model previews approximate supported materials and stored scale. They do not simulate encounter size, Alpha presentation, particle effects, or every material animation channel. Sound Studio plays individual recordings rather than complete interactive events, and PLA audio replacement is unavailable.

For interrupted writes and checkpoints, use [Output Safety and Recovery](Output-Safety-And-Recovery). Reports should include the editor, action, and safe diagnostic text, not game dumps, credentials, or private project data.
