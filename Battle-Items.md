# Battle Items

Battle Items restricts the player's ordinary Bag items during Sword and Shield battles. It is a Beta editor for supported 1.3.2 builds and can be installed independently of Camera Control.

## How To Use It

1. Validate your project and enable Beta Editors.
2. Open **Battle Items**, review its output, and apply it.
3. Copy the prepared output into the game mod installation.

A standalone installation blocks ordinary battle items without requiring Camera Hook or a settings file. If valid shared settings are installed, the game's Options menu provides the saved Yes/No choice. [Game Options](Game-Options) can configure the installed choice's starting and hidden policy.

## What Changes

The runtime checks the player's Bag use path before consuming an item or queuing an action. A blocked selection uses the stock unavailable item dialog. Original ball eligibility remains in force; this feature does not make every ball usable in every battle. Held items and opponent trainer item logic are separate mechanics.

For example, with battle items disabled, choosing an ordinary healing item shows the native refusal and returns to the Bag without consuming it. A ball still follows the game's original eligibility checks.

A copied, supported standalone Battle Items installation can be reviewed and registered without adding Camera Control, a Camera Hook, or console settings. See [Copied Native Installations](Gameplay-Settings#copied-native-installations) for recognition and safety limits.

## Shared Ownership

Battle Items shares the native runtime and Options resources with [Camera Control](Camera-Control) and [Gameplay Settings](Gameplay-Settings). Installing or removing it preserves their independent feature selections and compatible edits. Fresh standalone output omits settings files. Adding it to an existing shared installation preserves that installation's settings delivery and saved preferences.

Review binds the exact current output and protected native ranges. Changes after Review require a fresh plan. Unknown modifications are conflicts, not permission to replace the complete executable. Full gameplay acceptance remains a Beta limitation.
