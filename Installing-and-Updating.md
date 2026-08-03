# Installing And Updating

KM Editor is distributed as a Windows desktop application through the official GitHub Releases page.

## Choose One Installer

| Package | Best fit |
| --- | --- |
| `KM.Editor_<version>_x64-setup.exe` | Recommended for most users and the standard interactive installer. |
| `KM.Editor_<version>_x64_en-US.msi` | Useful for managed Windows installations that specifically prefer MSI packages. |

Install one package type and keep using that type for later manual updates. Installing both can create two Windows installation records for the same application.

Download only from the [official KM Editor Releases page](https://github.com/KotMatrosk1n/KM-Editor/releases). Each release also includes checksums and updater signatures for integrity verification.

## First Installation

1. Close any running KM Editor window.
2. Download one installer from the latest release.
3. Run the installer and review the Windows prompts.
4. Open KM Editor and confirm the installed version in **Settings**.
5. Set up your first project through [[Project Setup]].

If Windows shows a reputation warning, first confirm the file came directly from the official release and that its name and checksum match. Do not approve a copy from an unknown mirror just because the filename looks convincing.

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
4. For a native update, KM Editor downloads the signed installer and reports its progress.
5. Allow the installer to complete. KM Editor normally relaunches automatically. If automatic relaunch fails, choose **Restart KM Editor**.

Choose **Not Now** to defer the update. The Settings notice and detected action remain available, so returning later does not require another check. When no update is already detected, **Check for Updates** remains available for a manual refresh.

Your clean base folders and Output Roots are not application installation files. Updating KM Editor does not intentionally remove or rewrite those projects.

Before a native update downloads, KM Editor clears its disposable Scarlet/Violet and Legends Z-A data caches and releases clean loaded editor data. This prevents an older cache from following the new build. It does not delete source files or generated project output.

If the native updater cannot be used, KM Editor can open the release page so you can install the update manually.

## Uninstalling

Use the normal Windows **Installed apps** page to uninstall KM Editor. User-selected game dumps and Output Roots live outside the application installation and should be managed separately.

The setup EXE uninstaller can offer **Delete app data**. Selecting it removes KM Editor-owned local settings and caches, but not external folders you selected as game dumps, Output Roots, or exports. An updater-driven replacement never performs that cleanup.

Before deleting any project folder manually, confirm whether it contains:

* Your only clean base dump.
* An Output Root used by an active mod.
* An exported Game Dump or spreadsheet you still need.

The application cache for Scarlet, Violet, and Legends Z-A is disposable. It can also be cleared from KM Editor Settings before uninstalling.

## Common Installation Problems

| Symptom | Check |
| --- | --- |
| App does not open | Install pending Windows updates, confirm WebView2 Runtime is available, then reinstall from the official release. |
| Update check says the app is current | Compare the installed version in Settings with the latest release version. Prereleases are not treated as normal stable updates. |
| Update download fails | Check the internet connection, close other KM Editor windows, reopen the app, and retry once. Use the release page if it still fails. |
| Installer says files are in use | Close KM Editor and any installer window, then run the same installer again. |
| Two KM Editor entries appear in Installed apps | The EXE and MSI packages were probably both installed. Uninstall both entries, then reinstall only the package type you want to keep. |
| Project paths are empty after reinstalling | Select the existing folders again and press **Validate Paths**. Do not create a second dump merely because a remembered path was cleared. |

For editor and output problems, use the troubleshooting page for your game rather than reinstalling the application as the first response. Reinstallation fixes application files. It does not repair a mismatched game dump or conflicting mod output.

Game help: [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]] · [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] · [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
