# Project Setup

Project Setup is where KM Editor learns what game you are working on and where your files live. It is not glamorous, but it is the guardrail that keeps Sword edits from wandering into Shield files and making everyone sad.

## Runtime Requirements

Regular users do not need the development toolchain. The Windows app installer includes the desktop executable and the bundled backend bridge used by the editors.

For normal use, you need:

- Windows 10 or Windows 11.
- Microsoft Edge WebView2 Runtime if it is not already installed by Windows or Microsoft Edge.
- A clean Pokemon Sword or Pokemon Shield base RomFS dump.
- A clean matching base ExeFS dump.
- A LayeredFS output folder where KM Editor can write generated mod files.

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

- Base RomFS: the clean RomFS directory for the selected game.
- Base ExeFS: the clean ExeFS directory for the selected game.
- Output Root: the LayeredFS output folder KM Editor will write to.
- Save File: optional, used by viewers or tools that inspect save related data.

## Game Validation

KM Editor validates paths against the selected game. If Pokemon Sword is selected, Shield ExeFS data is treated as the wrong game, and vice versa. Wrong game validation prevents the editor groups from appearing so edits cannot be staged against mismatched base files.

RomFS files are largely shared between Sword and Shield, but ExeFS validation is still important because game specific executable data controls which project is actually being edited.

## Output Root Creation

The Create Output Root Folder button can create a blank output folder with the correct project folder name after the selected base RomFS and ExeFS validate for the chosen game. If Output Root is already populated, the button stays disabled so it does not overwrite the current choice.

## Remembered Paths

After a successful validation, KM Editor remembers paths separately for Sword and Shield. Changing games restores the remembered paths for that game, but validation is still required again before editors appear.

## Read Only State

If only the base paths are valid, KM Editor can still expose view only workflows. Editable workflows require a valid output root because the apply step needs somewhere safe to write LayeredFS output.

## Practical Advice

Validate after changing games, validate after changing paths, and do not reuse the wrong output root just because it happens to exist. KM Editor will try to stop obvious mismatches, but the cleanest projects are the ones that start organized.
