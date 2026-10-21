# Camera Hook

Camera Hook installs the settings support used by Sword and Shield's shared native controls in a selected emulator data folder. It is separate from preparing [Camera Control](Camera-Control) and other game edits in the project's Output Root.

## How To Use It

1. Close the game and validate the intended project.
2. Open **Camera Hook** and use discovery or Browse to select the emulator data folder.
3. Review the proposed settings installation and apply it.
4. Prepare the desired native features in their own editors and copy the resulting game files from Output Root to your mod installation.

Discovery checks normal application locations and asks you to choose if several valid folders exist. Browse also supports portable and custom installations. Existing prepared Camera output is not required to install this settings support.

Copied supported settings can be reviewed and registered while retaining saved choices. A settings file alone does not prove that Camera Control or another native feature is installed. Unknown settings and conflicting records still block registration. See [Copied Native Installations](Gameplay-Settings#copied-native-installations).

## File Ownership

| Emulator layout | Required directories | Settings destination |
| --- | --- | --- |
| Ryujinx or Ryubing | `mods`, `sdcard` | `sdcard/config/km-editor/gameplay-settings/<TITLE_ID>/` |
| Eden | `load`, `sdmc` | `sdmc/config/km-editor/gameplay-settings/<TITLE_ID>/` |

The operation owns `settings.bin` and its settings installation receipt. It does not copy, link, or remove the user's mod output. Saved preferences survive recognized repairs and upgrades. Foreign settings or ambiguous ownership block replacement.

For example, changing a model in Output Root does not require reinstalling Camera Hook. Conversely, removing game output does not remove the independently installed settings support. Use the hook's reviewed removal action when that support is no longer wanted.

Only the required data directories are validated. A recognized folder does not prove that the game is loading the intended mod, so check the game output installation separately.

Related: [Camera Control](Camera-Control), [Gameplay Settings](Gameplay-Settings), and [Battle Items](Battle-Items).
