# Project Setup

Project Setup is where KM Editor learns what game you are working on and where your files live. It is not glamorous, but it is the guardrail that keeps Sword edits from wandering into Shield files, Scarlet and Violet data from wandering into Sword and Shield workflows, or Legends Z-A data from using another game's services.

## Runtime Requirements

Regular users do not need the development toolchain. The Windows app installer includes the desktop executable and the bundled backend bridge used by the editors.

For normal use, you need:

* Windows 10 or Windows 11.
* Microsoft Edge WebView2 Runtime if it is not already installed by Windows or Microsoft Edge.
* A clean base RomFS dump for the selected game.
* A clean matching base ExeFS dump for the selected game.
* A LayeredFS output folder where KM Editor can write generated mod files.

You do not need to install .NET, Node.js, pnpm/npm, Rust, Visual Studio Build Tools, Git, Python, or any separate KM command line backend just to use the app.

## Required Paths

```mermaid
flowchart TB
    A["Selected game"] --> D["Path validation"]
    B["Clean base RomFS"] --> D
    C["Clean base ExeFS"] --> D
    D -->|Matches| E["Editors unlock"]
    D -->|Mismatch| F["Editors stay hidden"]
    G["LayeredFS output root"] --> H["Editable workflows"]
    E --> H
```

* Base RomFS: the clean RomFS directory for the selected game.
* Base ExeFS: the clean ExeFS directory for the selected game.
* Output Root: the LayeredFS output folder KM Editor will write to.
* Save File: optional, used by viewers or tools that inspect save related data.
* Optional S/V Project Support: Scarlet and Violet only setup for editors that need expanded archive access. Path validation does not require it. Editors or controls that need it stay disabled with an in app explanation until it is set.

## Game Validation

KM Editor validates paths against the selected game. If Pokemon Sword is selected, Shield ExeFS data is treated as the wrong game, and vice versa. Scarlet and Violet plus Legends Z-A also stay in their own game families so workflows cannot load another game's project state by accident.

Sword and Shield validation checks the clean base folders for the selected game. Scarlet and Violet and Legends Z-A validation expect the clean RomFS to include the Trinity archive pair:

```text
arc/data.trpfd
arc/data.trpfs
```

ExeFS validation is still important because game specific executable data controls executable backed editors. For Scarlet and Violet, [[Hyperspace Bypass]] checks the selected game's supported `exefs/main` build before it stages or applies anything.

Wrong game validation prevents the editor groups from appearing so edits cannot be staged against mismatched base files.

Optional S/V Project Support is separate from base path validation. A Scarlet or Violet project can still validate and open supported editors without it. When a workflow needs expanded archive access, KM Editor keeps only that workflow or control disabled and shows why.

## Trinity Cache Warmup

Scarlet and Violet projects can use [[Data Cache|Scarlet-and-Violet-Data-Cache]] to speed repeated editor loads. Legends Z-A projects can use [[Z-A Data Cache|Legends-Z-A-Data-Cache]] for the same kind of reusable Trinity data, but the caches and size settings are separate.

After successful validation, KM Editor can warm reusable data and show progress in Project Setup. When an existing cache is already complete, validation and game switching check whether project data changed before deciding to rebuild.

Cache warmup does not change output files or pending edits. It prepares reusable read data so later editor loads can avoid repeating the same expensive work.

See [[Scarlet And Violet Data Cache|Scarlet-and-Violet-Data-Cache]] and [[Legends Z-A Data Cache|Legends-Z-A-Data-Cache]] for cache modes, warmed data lists, invalidation rules, and performance details.

## Output Modes

Normal Sword and Shield editors write standalone LayeredFS output.

Normal Scarlet and Violet and Legends Z-A editors can write standalone LayeredFS output, Trinity Mod Manager output, or Trinity Bypass output from [[Changes and Apply]]:

| Mode | What KM Editor Writes |
| --- | --- |
| Standalone | Loose `romfs` files plus a patched `romfs/arc/data.trpfd` descriptor when needed. |
| Trinity Mod Manager | RomFS relative output files for Trinity Mod Manager packaging. |
| Trinity Bypass | Trinity Bypass compatible output for normal editor data. |

ExeFS editors write standalone output. [[Hyperspace Bypass]] writes `exefs/main`, so Trinity Mod Manager output is not offered for that editor.

## Output Root Creation

The Create Output Root Folder button can create a blank output folder with the correct project folder name after the selected base RomFS and ExeFS validate for the chosen game. If Output Root is already populated, the button stays disabled so it does not overwrite the current choice.

## Changing Output Root

After choosing a different Output Root, press Validate Paths before opening editors. A successful validation clears project scoped editor and tool data, rebuilds the project summary, and reloads affected workflows from the newly selected output across Sword, Shield, Scarlet, Violet, and Legends Z-A. You do not need to switch games to make the new output visible.

Changing project paths can change which layered files own a record, so pending work from the previous project is not carried into the new one.

## Remembered Paths

After a successful validation, KM Editor remembers paths separately for each supported game. Changing games restores the remembered paths for that game, but validation is still required again before editors appear.

## Read Only State

If only the base paths are valid, KM Editor can still expose view only workflows. Editable workflows require a valid output root because the apply step needs somewhere safe to write LayeredFS output.

## Practical Advice

Validate after changing games or project paths, and do not reuse the wrong output root just because it happens to exist. Switching editors or using Revert inside the same validated project does not require another path validation. KM Editor will try to stop obvious mismatches, but the cleanest projects are the ones that start organized.
