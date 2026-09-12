# Raid Dens

Raid Dens disables or restores the complete den interaction in Sword and Shield. It appears under **Tools**, directly below **Profanity Filter Bypass**.

## Use The Tool

1. Validate your project in [[Project Setup]].
2. Open **Tools > Raid Dens**, choose **Start Editing**, and select whether den interaction is disabled.
3. Stage the setting, then review and Apply through [[Changes and Apply]].
4. To restore interaction, turn the setting off and apply the reviewed change.

| With den interaction disabled | Result |
| --- | --- |
| Open the den menu or start its raid | Disabled |
| Collect Watts at the den | Disabled |
| Insert or consume a Wishing Piece there | Disabled |
| See dens and beams | Unchanged |
| Join through Y-Comm | Unchanged |
| Enter Dynamax Adventures | Unchanged |

This is an interaction control, not a deletion of raid data or a blanket ban on every raid entry route. To change encounters or rewards, use the corresponding raid editors.

## What It Writes

The setting changes the den dispatch destination in `romfs/bin/script/amx/wide_road.amx`. It is a RomFS script edit and does not require an ExeFS patch. Other dispatch cases and unrelated compatible script edits remain intact.

For example, disabling dens and changing a trainer whiteout setting that also uses `wide_road.amx` can share the output. Restoring den interaction preserves the Whiteout changes rather than replacing the whole file with vanilla.

## Compatibility And Recovery

[[Trainer Whiteout]] preserves the Raid Dens hook, and Raid Dens preserves recognized Whiteout changes. [[60FPS Patch]] and [[Trainer Dynamax]] have separate owned targets or regions.

Missing generated output is created only when required by Apply. Malformed scripts and incompatible edits to the owned dispatch remain errors. Review again after changing output; restoring interaction does not grant permission to delete unrelated content.

Related: [[Raid Battles Editor]], [[Raid Rewards Editor]], [[Dynamax Adventures]], and [[Trainer Whiteout]].
