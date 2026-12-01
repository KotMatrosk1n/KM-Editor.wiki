# Installing And Updating

KM Editor is distributed as a Windows desktop application through the official GitHub Releases page.

## Download The Current Setup

Current releases publish one interactive Windows package:

`KM.Editor.Setup_<version>_x64.exe`

Download it only from the [official KM Editor Releases page](https://github.com/KotMatrosk1n/KM-Editor/releases). The same release includes `SHA256SUMS.txt` so you can verify the downloaded bytes. Updater signatures are used by KM Editor's built-in updater and are not a second installer to run.

KM Editor 2.4.0 introduced the current setup. Releases through 2.3.6 used the older EXE and MSI packages. The current setup can detect supported older installations and upgrade them without asking you to keep choosing between package formats.

Users on 2.5.8 should update to 2.5.9 or later before continuing large or combined editing sessions. The newer release fixes draft and Trainer staging failures, long-request hangs, output transaction issues, and Legends Z-A Gift Review failures. Updating the application does not repair previously generated mod files automatically; inspect existing output and use [[Output Safety And Recovery]] when a write was interrupted or remains blocked.

## Runtime Requirements

KM Editor 2.7.0 uses **.NET 11 and C# 15**. The Windows package includes its managed runtime; users do not need to install the SDK. The x64 setup checks the required SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, and CX16 processor support before opening its managed interface. AVX2 is not required.

For source builds, follow the current [contributor requirements](https://github.com/KotMatrosk1n/KM-Editor/blob/master/CONTRIBUTING.md), including SDK 11.0.100 and Node 26.13.1. Source build requirements are separate from installing the published package.

## First Installation

1. Close any running KM Editor window.
2. Download one installer from the latest release.
3. Run the setup. A fresh installation is registered for the current user.
4. Choose whether to create Start menu and desktop shortcuts, then select **Install**.
5. Open KM Editor and confirm the installed version in the [[Welcome Hub]] or **Settings > Updates**.
6. Choose your game, open it, and set up your first project through [[Project Setup]].

Saved configurations remain usable after an app update. Opening a game restores its saved paths and waits for **Validate Paths** before loading game data. Existing output history and checkpoints remain available for the same game and output folder, including after correcting source or support paths.

If Windows shows a reputation warning, first confirm the file came directly from the official release and that its name and checksum match. Do not approve a copy from an unknown mirror just because the filename looks convincing.

## How Setup Owns The Installation

The published EXE is the one entry point for install, update, repair, and uninstall. It verifies its embedded setup payload before that payload changes application state. The setup engine then owns detection, planning, cached maintenance, progress, cancellation, rollback, and the installed application package.

```mermaid
flowchart LR
    A["Published KM Editor setup"] --> B["Verify embedded payload"]
    B --> C["Detect existing installation"]
    C --> D{"Requested action"}
    D -->|"Install or update"| E["Plan and apply package"]
    D -->|"Repair"| F["Restore owned application files"]
    D -->|"Uninstall"| G["Remove owned installation"]
    E --> H["Registered KM Editor installation"]
    F --> H
```

The installer registration, application files, shortcuts, and rebuildable cache are owned application state. Your selected Base RomFS, Base ExeFS, Output Roots, exports, and other project folders remain external data. This ownership boundary is why repair can restore application files without rebuilding a game project.

When the setup upgrades a supported older per-machine installation, it keeps that established scope instead of silently moving the application into a per-user registration.

## Updating Inside KM Editor

```mermaid
flowchart LR
    A["Launch KM Editor"] --> B["Silent update check"]
    B --> C{"Update available?"}
    C -->|No| D["Keep editing"]
    C -->|Yes| E["Settings shows a gold notice"]
    E --> F["Review release"]
    F --> G["Install Update"]
    F --> H["Open Release when needed"]
    G --> I["App relaunches"]
```

1. Launch KM Editor. The installed desktop app checks for a newer stable release without opening a prompt.
2. When Settings shows a gold `!`, open it and choose **Install Update** or **Open Release**.
3. Review the version and release information, then confirm the action.
4. For a native update, KM Editor downloads the files it needs, verifies the signed setup, and reports progress.
5. Allow the installer to complete. KM Editor normally relaunches automatically. If automatic relaunch fails, choose **Restart KM Editor**.

Choose **Not Now** to defer the update. The Settings notice and detected action remain available, so returning later does not require another check. When no update is already detected, **Check for Updates** remains available for a manual refresh. It revalidates the updater manifest and, if that reports no update, checks the latest stable GitHub Release without reusing a cached response. A newer release offers **Install Update** when native installation is available, or **Open Release** when manual installation is needed. The detected action becomes available without restarting the app.

Your clean base folders and Output Roots are not application installation files. Updating KM Editor does not intentionally remove or rewrite those projects.

Before a native update downloads, KM Editor clears its disposable Sword/Shield, Scarlet/Violet, and Legends Z-A data caches and releases clean loaded editor data. This prevents an older cache from following the new build. It does not delete source files or generated project output.

If the native updater cannot be used, KM Editor can open the release page so you can install the update manually.

The automatic and manual routes converge on the same setup ownership. A manual run shows the full interface; an in-app update can run the compatible update path and return control to KM Editor for relaunch.

### Smaller Application Updates

KM Editor 2.7.3 and later can cache their verified setup for smaller application updates. When a later release offers a patch for a matching cached installer, KM Editor downloads the differences, rebuilds the new installer, and verifies its signature before running it. It downloads the full installer when a matching cached file or patch is unavailable, or when the rebuilt file fails verification.

### Artwork Downloads

KM Editor checks for artwork when it starts. To run the check yourself, open **Settings > Updates > Check for Artwork Updates**. On the first run and after changes, the app can download the artwork it needs separately. The signed artwork manifest lets KM Editor reuse verified files and download the files that changed, are missing, or need repair. **Settings > Updates** shows the installed artwork version separately from the app version and displays the download size and progress when needed. The Windows installer also shows progress when it downloads artwork.

## Repairing The Application

Run the current setup again or open KM Editor from **Installed apps** and choose the available maintenance action. **Repair** verifies and restores setup-owned application files while keeping the registered installation scope and saved shortcut choices.

Repair is appropriate when an application binary or shortcut is missing. It does not repair a game dump, change an Output Root, resolve two mods that own the same file, or clear a pending edit session. Use the selected game's troubleshooting page for those project-level problems.

## Uninstalling

Use the normal Windows **Installed apps** page to uninstall KM Editor. User-selected game dumps and Output Roots live outside the application installation and should be managed separately.

The uninstaller offers **Also delete my KM Editor settings**. Leave it unchecked to preserve preferences, remembered paths, and other settings. Rebuildable editor cache is removed either way. Selecting it removes KM Editor-owned settings as well, but never external folders you selected as game dumps, Output Roots, or exports. An updater-driven replacement never performs full settings cleanup.

Before deleting any project folder manually, confirm whether it contains:

* Your only clean base dump.
* An Output Root used by an active mod.
* An exported Game Dump or spreadsheet you still need.

The application caches for Sword/Shield, Scarlet/Violet, Legends Z-A, and Legends Arceus are disposable. The selected family's cache can also be cleared from KM Editor Settings before uninstalling.

## Progress During Setup

The Windows setup shows its current operation, package progress, elapsed time, and how recently progress changed during preparation and installation. Where a total is known, progress follows reported work rather than an animated estimate. A quiet interval does not by itself prove that setup has failed; use the current status and available cancellation action.

Inside KM Editor, supported loads, asset preparation, Apply, exports, and update downloads show completed work or bytes when the operation supplies a reliable total. A phase without a known total remains indeterminate. Download progress and installation progress describe different operations, not one invented overall percentage.

## Common Installation Problems

| Symptom | Check |
| --- | --- |
| App does not open | Install pending Windows updates, confirm WebView2 Runtime is available, then reinstall from the official release. |
| Update check says the app is current | Compare the installed version in Settings with the latest release version. Prereleases are not treated as normal stable updates. |
| Update download fails | Check the internet connection, close other KM Editor windows, reopen the app, and retry once. Use the release page if it still fails. |
| Installer says files are in use | Close KM Editor and any installer window, then run the same installer again. |
| An older install is not upgraded | Run the latest official setup directly. If it reports an ownership conflict, do not delete folders by hand; use the older registered uninstaller, then run the current setup again. |
| Project paths are empty after reinstalling | Select the existing folders again and press **Validate Paths**. Do not create a second dump merely because a remembered path was cleared. |

For editor and output problems, use the troubleshooting page for your game rather than reinstalling the application as the first response. Reinstallation fixes application files. It does not repair a mismatched game dump or conflicting mod output.

Game help: [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]] · [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] · [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]

## Building From Source

For the current SDK requirements and development commands, see the [contributor guide](https://github.com/KotMatrosk1n/KM-Editor/blob/master/CONTRIBUTING.md#development-setup). The current source uses .NET 11 and C# 15. Source requirements can differ from those of the latest packaged release. Official setup packages include the .NET runtime they require.
