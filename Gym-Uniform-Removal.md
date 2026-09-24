# Gym Uniform Removal

Gym Uniform Removal keeps the player in their current outfit during Sword and Shield gym challenges and leader battles.

## Before You Start

Validate the matching Sword or Shield Base ExeFS and a writable Output Root. The selected game determines the exact build-specific patch.

## How To Use It

1. Open **Advanced Editors > Gym Uniform Removal**.
2. Stage Install, review the plan, and apply it.
3. Stage Uninstall to remove only this feature's patch file.

If the editor reports a legacy patch from version 2.6.3 or earlier, Stage Install again in 2.6.4 or later. Review and apply the replacement to correct its executable address. Existing `exefs/main` edits remain unchanged.

The gym flow still runs. The small handler simply reports that the outfit change succeeded without replacing the current outfit.

## Example

Install the patch while wearing the outfit you want to keep. Entering a supported gym sequence still advances through its normal flow, but the outfit-change handler no longer replaces that outfit. Removing the patch restores the original handler behavior.

## Technical Details

This feature is deliberately isolated from the ownership-aware generated executable:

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

Patch addresses include the `0x100` executable header that precedes mapped segment bytes during IPS application. The Sword record targets `0x1472700`, corresponding to text offset `0x1472600`; Shield uses `0x1472730`, corresponding to text offset `0x1472630`. Older recognized records omitted that displacement and must be refreshed. Unknown payloads are never corrected by guessing an address.

Status checks cover both the source handler and the existing artifact. A current or recognized compatible patch can be refreshed. A legacy shape can be migrated. A file with the correct build-ID name but unknown payload is foreign and is never replaced automatically.

## Output And Safety

This feature writes a tiny build-specific IPS32 file under Output Root `exefs/`; it does not rewrite generated `exefs/main`. That keeps it separate from Catch Cap, IV Screen, Royal Candy, and other executable owners.

KM Editor will not overwrite an unknown patch already using the same build-specific filename.

## Common Problems Or Limits

- **The uniform still appears:** confirm the generated patch file is loading for the exact build.
- **Status is foreign:** another file occupies the expected patch name and is not recognized as KM output.
- **Staging is blocked:** selected game, build identity, or handler bytes do not match.

Related: [[Fashion Unlock]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
