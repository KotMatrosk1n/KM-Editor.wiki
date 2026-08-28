# Gameplay Settings

Gameplay Settings offers two build-guarded ways to control Experience Share, Experience Rate, and Supported EXP Level Cap. **Fixed executable values** apply one reviewed configuration until you patch again. The Beta **Native Gameplay Menu** adds the supported controls to a game-owned in-game menu so values can be changed during play and kept across launches.

Both methods write only to Output Root and never modify Base ExeFS or Base RomFS. They control the same verified gameplay paths, so KM Editor prevents them from being installed together.

## Supported Builds

| Game | Supported build | Experience Share | Experience Rate | Supported EXP Level Cap |
| --- | --- | --- | --- | --- |
| Sword and Shield | 1.3.2 | Battle and catch recipients that use the verified retail Share decision | Final battle and catch awards after the retail calculator and modifiers | Final battle and catch awards on the same verified path |
| Scarlet and Violet | 4.0.0 | Eligible nonparticipants on the verified additional-party normal battle path | Awards returned by the verified normal battle calculator | Standard local-player party recipients on the verified normal battle award path |
| Pokemon Legends Z-A | 2.0.2 | The two verified battle award builders and their retail participant checks | Final award accumulation on both verified battle paths | Final recipient totals on both verified battle paths |

The selected edition must match its own exact executable profile. A supported version number is not enough when the executable identity, layout, or protected bytes differ.

## Choose How The Settings Are Applied

Open **Beta Editors > Gameplay Settings**, then choose one method:

- **Fixed executable values** writes the selected values into `exefs/main`. They remain fixed until another reviewed apply or a return to vanilla.
- **Native in-game controls** installs an exact-build ExeFS and RomFS package. It adds native rows or a page to an existing game-owned menu and uses the game's normal navigation, focus, apply, and back behavior.

The Native Gameplay Menu does not use a cheat manager or external overlay. Its settings are changed in game and saved in the KM settings journal.

## Available Controls

### Experience Share

Experience Share selects whether the verified award path includes eligible nonparticipants. Turning it off uses the supported path's disabled decision. Turning it on uses the exact retail decision.

The active participant path in Scarlet and Violet remains retail behavior. Sword and Shield and Pokemon Legends Z-A use the separate verified paths listed in the supported-build table.

### Experience Rate

Experience Rate accepts 0 through 500 percent in 10 percent steps. It scales only the verified final award path for the selected game.

- A zero original award remains zero.
- A zero percent rate produces zero.
- A nonzero rate keeps a positive award at least one after flooring.
- Large calculations saturate instead of wrapping.
- Returning the rate to 100 percent restores the supported retail rate.

### Supported EXP Level Cap

Supported EXP Level Cap accepts Off or any level from 1 through 100. It limits the final supported award so the recipient does not advance beyond the selected level. A recipient already above the cap is not lowered, and the cap uses that Pokemon's retail species and form growth rule.

The cap is deliberately bounded to the verified battle EXP paths. Candy, item, scripted, Camp, Poke Jobs, Picnic, auto-battle, and other unlisted award sources keep retail behavior. The editor shows the applicable exclusions for the selected game.

## Fixed Executable Values

1. Select the exact game and validate clean Base RomFS, clean Base ExeFS, and a separate Output Root in [[Project Setup]].
2. Open **Beta Editors > Gameplay Settings** and select **Fixed executable values**.
3. Read the scope shown on each control. An available control has matched the selected game, supported build, executable layout, and owned instruction regions.
4. Acknowledge the Beta warning, choose the settings, and select **Review Changes**.
5. Confirm the exact before and after values in the single-use review.
6. Select **Apply Settings**.

Static settings stay fixed in the resulting `exefs/main`. To remove the supported changes, select **Set Vanilla Values**, review the inverse changes, and apply them.

If Base ExeFS or Output Root is missing, the editor routes back to Project Setup. If the output needs recovery, finish that recovery in [[Output Safety And Recovery]] before reviewing another settings change.

## Native Gameplay Menu

The Beta Native Gameplay Menu installs an exact-build guest module, derived executable files, and transformed stock-menu data. It provides:

- Experience Share On or Off.
- Experience Rate from 0 through 500 percent in 10 percent steps.
- Supported EXP Level Cap Off or any level from 1 through 100.

Before installation, apply the fixed values at Experience Share On, Experience Rate 100 percent, and Supported EXP Level Cap Off. A pending fixed-values draft must be applied or reset first. Fixed controls remain locked while a native package is installed or when KM Editor detects an incomplete, unmanaged, conflicting, or invalid package state.

### Install Or Upgrade

1. Select **Native in-game controls**.
2. Confirm that the package status is **Ready to install**, **Ready to install with your existing executable**, or **Upgrade available**.
3. Select the installation target to see its exact copy paths.
4. Select **Review installation** or **Review upgrade**.
5. Review every source fingerprint, dependency, preserved input, and generated target.
6. Confirm the single-use review and apply the operation.
7. Fully close the game before copying the generated files to their destination.

An installation starts with Experience Share On, Experience Rate 100 percent, and Supported EXP Level Cap Off. Change those values from the added in-game controls after launching the game.

Use **Review removal** to remove a complete KM-managed package. Removal deletes only the exact owned package inventory and preserves unrelated output files.

### Generated Package

KM Editor always writes one console-shaped package under Output Root:

```text
atmosphere/contents/<TITLE_ID>/exefs/main
atmosphere/contents/<TITLE_ID>/exefs/main.npdm
atmosphere/contents/<TITLE_ID>/exefs/subsdk9
atmosphere/contents/<TITLE_ID>/romfs/...
config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
config/km-editor/gameplay-settings/<TITLE_ID>/bundle.manifest
```

The derived `main` and `main.npdm` contain the exact-build hooks and permissions needed by the native menu. `subsdk9` is KM's guest module. The transformed RomFS files add the menu rows and labels. `settings.bin` stores the selections, and `bundle.manifest` records ownership and integrity information.

No SDK DLL, cheat file, cheat manager, or overlay is required. The guest module resolves the game's existing runtime functions only after the exact executable checks pass.

Choosing an installation target changes the copy instructions, not the generated package. KM Editor never writes directly into a console SD card or emulator data folder.

### Console Installation

Fully close the game. Copy the generated `atmosphere` and `config` folders from Output Root into the console SD card root, merge folders when prompted, and relaunch the game.

The title layer goes to:

```text
<Console SD card root>/atmosphere/contents/<TITLE_ID>/exefs
<Console SD card root>/atmosphere/contents/<TITLE_ID>/romfs
```

The settings journal goes to:

```text
<Console SD card root>/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
```

### Ryujinx And Ryubing Installation

Fully close the game. Use **Open Mods Directory**, create a folder named `KM Gameplay Settings`, and copy the generated title-layer folders to:

```text
<Emulator data folder>/mods/contents/<TITLE_ID>/KM Gameplay Settings/exefs
<Emulator data folder>/mods/contents/<TITLE_ID>/KM Gameplay Settings/romfs
```

Copy the generated `config` folder into the configured emulated SD root. Its default settings destination is:

```text
<Emulator data folder>/sdcard/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
```

Enable the mod before relaunching the game.

### Eden Installation

Fully close the game. Use **Open Mod Data Location**, create a folder named `KM Gameplay Settings`, and copy the generated title-layer folders to:

```text
<Eden data folder>/load/<TITLE_ID>/KM Gameplay Settings/exefs
<Eden data folder>/load/<TITLE_ID>/KM Gameplay Settings/romfs
```

Copy the generated `config` folder into Eden's configured emulated SD root. Its default settings destination is:

```text
<Eden data folder>/sdmc/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
```

Enable the mod under **Configure Game > Add-ons** before relaunching.

## Compatible Existing Executables

The Native Gameplay Menu can compose with a compatible non-vanilla `exefs/main` when the current KM ownership ledger proves that the executable is safe to preserve. The existing standalone executable is treated as a read-only composition source. KM Editor creates the package's derived title-layer executable without rewriting that source.

Composition is allowed only when all of these checks succeed:

- The executable belongs to the selected title and exact supported build.
- The current KM ledger owns the standalone executable and identifies its source.
- The complete source length and fingerprint match the reviewed input.
- Every native-menu preimage and reserved region is still exact.
- Existing edits do not overlap the regions required by the native menu.
- No incompatible guest runtime slot or package target is occupied.

Compatible edits outside the native-menu regions are preserved byte for byte. The source fingerprint, protected preimages, exact regions, package inventory, and output state are bound to the single-use review. If any input changes before apply, KM Editor rejects the stale review without changing package files.

An unmanaged executable, unsupported build, malformed image, changed owned region, missing ledger claim, occupied runtime slot, or ambiguous source fails closed. KM Editor does not guess, overwrite, discard, or silently adopt those edits.

## Review, Ownership, And Recovery

Native package install, upgrade, and removal use a complete reviewed target inventory. KM Editor verifies the selected game, exact build, Base ExeFS, Base RomFS, current output, source fingerprints, package manifest, settings journal, and ownership state before the write and again when applying it.

The operation is rejected if the review expires, is reused, or no longer matches the project. Package writes use the guarded Output Root workflow. A failed write is rolled back; if recovery is required, no further package operation is available until [[Output Safety And Recovery]] resolves it.

Unknown files are not deleted during removal. Changed, missing, unmanaged, malformed, or conflicting package files produce a diagnostic instead of being overwritten.

## Static Output Ownership

```mermaid
flowchart LR
    A["Verified Base ExeFS main"] --> C["Recognize current settings"]
    B["Recognized effective Output Root main"] --> C
    C --> D["Create single-use review"]
    D --> E["Recheck source, output, and ownership"]
    E --> F["Write or delete managed exefs/main"]
```

Static load, review, and apply each verify the clean base, current effective executable, output target, and ownership state. A changed base, changed output, different project, stale output inventory, or recovery state requires a new review.

Static Gameplay Settings can compose with compatible KM-managed executable features. It changes only its recognized hooks and owned code while preserving unrelated recognized content and other active ownership claims.

A pre-existing `exefs/main` without matching project ownership is editable only when the exact game-build analyzer recognizes the complete effective image. The first reviewed apply records bounded Gameplay Settings ownership while preserving unrelated bytes. Adopted files are not eligible for whole-file deletion. An unknown build, malformed image, protected-target conflict, or unrecognized patch remains blocked.

Returning every available setting to vanilla restores the exact owned base regions. If Gameplay Settings was the only reason KM Editor created the executable and the result matches the verified base byte for byte, Apply removes the redundant Output Root override and its ownership record. A safely adopted pre-existing file remains in place even when its recognized settings return to vanilla. If another compatible feature still needs the file, its claims and bytes remain.

## Important Limits

- The Native Gameplay Menu remains Beta while emulator and physical-console runtime canaries are completed for every supported game and build. Exact executable mapping, package generation, and ownership checks do not replace those runtime canaries.
- Generated executable output is locked to the exact supported game build. Remove the native package before updating the game, then regenerate it only after KM Editor supports the new build.
- Fixed executable values and the Native Gameplay Menu control the same hooks and cannot be layered together.
- The controls cover only the verified award paths listed above. A visible setting is not a global rule for every possible Experience source.
- Unknown changes inside protected hooks or owned code regions remain blocked. KM Editor does not guess how to merge foreign executable code.

See also [[ExeFS Patches]], [[Editing Workflow]], and [[Output Safety And Recovery]].
