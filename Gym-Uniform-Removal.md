# Gym Uniform Removal

Gym Uniform Removal keeps the player in their current outfit during Sword and Shield gym challenges and leader battles.

## Before You Start

Validate the matching Sword or Shield Base ExeFS and a writable Output Root. The selected game determines the exact build-specific patch.

## How To Use It

1. Open **Advanced Editors > Gym Uniform Removal**.
2. Stage Install, review the plan, and apply it.
3. Stage Uninstall to remove only this feature's patch file.

The gym flow still runs. The small handler simply reports that the outfit change succeeded without replacing the current outfit.

## Output And Safety

This feature writes a tiny build-specific IPS32 file under Output Root `exefs/`; it does not rewrite generated `exefs/main`. That keeps it separate from Catch Cap, IV Screen, Royal Candy, and other executable owners.

KM Editor will not overwrite an unknown patch already using the same build-specific filename.

## Common Problems Or Limits

- **The uniform still appears:** confirm the generated patch file is loading for the exact build.
- **Status is foreign:** another file occupies the expected patch name and is not recognized as KM output.
- **Staging is blocked:** selected game, build identity, or handler bytes do not match.

Related: [[Fashion Unlock]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
