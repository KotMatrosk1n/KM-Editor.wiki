# Gym Uniform Removal

Gym Uniform Removal keeps the player in their current outfit during the Motostoke opening ceremony, Gym Challenges, and Gym Leader battles in Sword and Shield.

## Before You Start

Validate the matching Sword or Shield Base ExeFS and a writable Output Root. The selected game determines the exact build-specific patch.

## How To Use It

1. Open **Advanced Editors > Gym Uniform Removal**.
2. Stage Install, review the plan, and apply it.
3. Stage Uninstall to remove only this feature's patch file.

For an existing loose patch, choose **Stage Reinstall**, then review and apply. If the previous stub is baked into `exefs/main`, choose **Stage Install** with the original Base ExeFS available. The plan restores the original bytes at the previous location and adds the corrected patch, preserving unrelated executable edits. [Advanced Mod Merger](Mod-Merger) can also repair recognized inputs during a merge.

The gym flow still runs. The small handler simply reports that the outfit change succeeded without replacing the current outfit.

## Example

Install the patch while wearing the outfit you want to keep. Entering a supported gym sequence still advances through its normal flow, but the outfit-change handler no longer replaces that outfit. Removing the patch restores the original handler behavior.

## Technical Details

The regular install writes a standalone patch alongside other executable edits.

```mermaid
flowchart LR
    A["Gym Uniform Removal"] --> B["Build-specific IPS32 file"]
    C["Catch Cap, IV Screen, and other owners"] --> D["Generated exefs/main"]
    B --> E["Active ExeFS output"]
    D --> E
```

The target filename is the full executable build ID:

| Game | Output file |
| --- | --- |
| Sword 1.3.2 | `exefs/A3B75BCD3311385AEED67FBEEB79CBB7BF02F471.ips` |
| Shield 1.3.2 | `exefs/A16802625E7826BF83B6F9708E475B912A9AB7DF.ips` |

The IPS32 artifact contains the `IPS32` header, one patch record carrying an eight-byte payload at the game-specific handler offset, and the `EEOF` terminator. Its payload is a return-true stub equivalent to `mov w0, #1` followed by `ret`.

Patch addresses include the `0x100` executable header that precedes mapped segment bytes during IPS application. The Sword record targets `0x1472600` at text offset `0x1472500`. Shield uses `0x1472630` at text offset `0x1472530`. Reinstall to update a recognized earlier record. Foreign payloads are preserved.

Status checks cover both the source handler and the existing artifact. A current or recognized compatible patch can be refreshed. A legacy shape can be migrated. A file with the correct build-ID name but unknown payload is foreign and is never replaced automatically.

## Output And Safety

The normal install writes a build-specific IPS32 file under Output Root `exefs/`. Repairing a recognized baked patch also restores the affected bytes in `exefs/main` from Base ExeFS.

KM Editor will not overwrite an unknown patch already using the same build-specific filename.

## Common Problems Or Limits

- **The uniform still appears:** confirm the generated patch file is loading for the exact build.
- **Status is foreign:** another file occupies the expected patch name and is not recognized as KM output.
- **Staging is blocked:** selected game, build identity, or handler bytes do not match.

Related: [[Fashion Unlock]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
