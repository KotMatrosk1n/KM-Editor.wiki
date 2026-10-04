# Gameplay Settings

Gameplay Settings installs the Beta Native Gameplay Menu for exact supported builds. It adds Experience Share, Experience Rate, and Supported EXP Level Cap to a game owned menu, uses the game's normal navigation and apply behavior, and saves the selected values across launches. It does not require a cheat manager or external overlay.

KM Editor installs directly into a selected emulator data folder or generates a Console package under Output Root. Base ExeFS and Base RomFS remain unchanged.

## Sword And Shield Menu Location

In Sword and Shield, open **X > Options** for Experience Share, Experience Rate and EXP Level Cap. These controls use the normal Options navigation and save behavior. The other game families retain their own supported menu integration.

Upgrading a recognized older package removes the old owned PC menu components and preserves saved gameplay values. Modified or foreign files remain protected. A failed gameplay settings save keeps the drafts available rather than reporting success, and Restore Defaults restores vanilla gameplay values before stock options.

## Supported Builds

| Game | Supported build | Experience Share | Experience Rate | Supported EXP Level Cap |
| --- | --- | --- | --- | --- |
| Sword and Shield | 1.3.2 | Battle and catch recipients that use the verified retail Share decision | Final battle and catch awards after the retail calculator and modifiers | Final battle and catch awards on the same verified path |
| Scarlet and Violet | 4.0.0 | Eligible nonparticipants on the verified additional-party normal battle path | Awards returned by the verified normal battle calculator | Standard local-player party recipients on the verified normal battle award path |
| Pokemon Legends Z-A | 2.0.2 | The two verified battle award builders and their retail participant checks | Final award accumulation on both verified battle paths | Final recipient totals on both verified battle paths |

The selected edition must match its own exact executable profile. A supported version number is not enough when the executable identity, layout, or protected bytes differ.

## Install Or Refresh

1. Close the game and validate the intended project in [[Project Setup]].
2. Open **Beta Editors > Gameplay Settings**.
3. Choose Console, Ryujinx or Ryubing, or Eden as the installation target.
4. For an emulator, choose its data folder. KM checks only the required mod and emulated SD folders. Other emulator folders do not affect validation.
5. Select the offered review action and inspect the executable source, preserved input, settings journal, and complete target inventory.
6. Confirm and apply the single-use review.
7. For Console output, copy the generated title and configuration folders to the SD card. Emulator installation already places them in the selected data folder.
8. Enable the mod if needed, relaunch the game, and use the added in game controls.

An installation starts with Experience Share On, Experience Rate 100 percent, and Supported EXP Level Cap Off unless KM Editor migrates an exactly recognized earlier Gameplay Settings configuration. A refresh regenerates the current package when its content or selected target layout has changed without presenting it as a newer package version.

Use **Review removal** to remove a complete KM-managed package. Removal deletes only the exact owned package inventory and preserves unrelated output files.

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

## What KM Editor Creates

The selected installation target determines the package layout. Choose an emulator data folder separate from the project Output Root and base sources. The folder must contain `mods` and `sdcard` for Ryujinx or Ryubing, or `load` and `sdmc` for Eden. KM creates the owned package paths beneath those folders.

### Console

Generated title layer:

```text
<Output Root>/atmosphere/contents/<TITLE_ID>/exefs
<Output Root>/atmosphere/contents/<TITLE_ID>/romfs
```

Copy those folders into:

```text
<Console SD card root>/atmosphere/contents/<TITLE_ID>/exefs
<Console SD card root>/atmosphere/contents/<TITLE_ID>/romfs
```

### Ryujinx Or Ryubing

KM installs directly into:

```text
<Emulator data folder>/mods/contents/<TITLE_ID>/KM-Gameplay-Settings/exefs
<Emulator data folder>/mods/contents/<TITLE_ID>/KM-Gameplay-Settings/romfs
```

Enable the mod before relaunching.

### Eden

KM installs directly into:

```text
<Eden data folder>/load/<TITLE_ID>/KM-Gameplay-Settings/exefs
<Eden data folder>/load/<TITLE_ID>/KM-Gameplay-Settings/romfs
```

Enable the mod under **Configure Game > Add-ons** before relaunching.

### Settings Journal

Console output also creates:

```text
<Output Root>/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
<Output Root>/config/km-editor/gameplay-settings/<TITLE_ID>/bundle.manifest
```

For Console output, copy the generated `config` folder to the SD card root. Emulator installation writes the journal and its adjacent manifest directly into the required emulated SD folder:

```text
<Emulator data folder>/sdcard/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
<Eden data folder>/sdmc/config/km-editor/gameplay-settings/<TITLE_ID>/settings.bin
```

The target layer contains a derived `main`, a capability-adjusted `main.npdm`, the `subsdk9` guest module, and transformed RomFS menu assets. `settings.bin` stores the active choices. `bundle.manifest` binds the exact package inventory, integrity state, and ownership needed for refresh, removal, and recovery.

No SDK DLL, cheat file, cheat manager, or external overlay is required. The guest module resolves the game's existing runtime functions only after the exact executable checks pass.

Console packages remain an export workflow. Emulator install, refresh, and removal operate directly on the selected data folder after review.

## Compatible Existing Executables

KM Editor can build from the verified Base executable, a standalone executable identical to Base, or a compatible existing KM executable that passes the complete ownership and semantic checks for its exact game and build. The standalone executable is a read only composition source. KM writes a derived executable inside the selected native-menu package and leaves the source untouched.

Current KM-managed output must match its ownership ledger and preservation contract. Older known KM output can be accepted without a current ledger only when its complete feature state exactly matches an accepted KM output. A change at the same location as a known edit is not enough by itself.

An exactly recognized legacy fixed Gameplay Settings executable is migrated rather than layered. KM restores the retired fixed hooks in the derived executable and initializes the native settings journal with the recognized Experience Share, Experience Rate, and Level Cap values. The original standalone executable remains unchanged.

Unknown bytes, malformed output, a stale ownership record, an occupied native runtime slot, a protected-region overlap, or an ambiguous legacy state blocks installation. KM does not guess which bytes are safe.

Compatible edits outside the native-menu regions are preserved byte for byte. The source fingerprint, protected preimages, exact regions, package inventory, selected installation target, and output state are bound to the single-use review. If an input changes before apply, KM Editor rejects the stale review without changing package files.

KM Editor verifies recognized standalone executables by decoded content and registered feature ownership, not by compressed file length alone. Recompression can add zero-only padding between or after encoded segments. That serialization difference is accepted only when the original opaque bytes remain an exact prefix and the decoded segments, headers, hashes, registered feature inverses, owned preimages, NPDM, and runtime-slot checks still pass. Shortened padding, changed prefix bytes, and nonzero extensions remain blocked.

This allows verified Z-A Dex Layout and Type Chart output, supported Scarlet and Violet executable combinations, and supported Sword and Shield executable combinations to remain present when Gameplay Settings derives its package. A Sword and Shield Dynamax Adventures executable without its paired Adventure data remains blocked because `main` alone cannot prove the combined feature state. Valid same-project preservation ownership remains supported.

```mermaid
flowchart LR
    A["Verified Base executable"] --> C["Compatibility and ownership review"]
    B["Optional recognized standalone executable"] --> C
    C --> D["Derived native-menu executable"]
    C --> E["Initial settings journal"]
    D --> F["Selected target package"]
    E --> F
```

## Review, Ownership, And Recovery

Install, upgrade, refresh, and removal use a complete reviewed target inventory. KM Editor verifies the selected game, exact build, Base ExeFS, Base RomFS, executable source, package manifest, settings journal, target layout, and ownership state before the write and again when applying it.

The operation is rejected if the review expires, is reused, or no longer matches the project or selected destination. Package writes use the guarded output transaction workflow, including for emulator destinations. A failed write is rolled back. If recovery is required, no further package operation is available until [[Output Safety And Recovery]] resolves it.

Unknown files are not deleted during removal. Changed, missing, unmanaged, malformed, conflicting, or second-target package files produce a diagnostic instead of being overwritten.

## Stock Options, Held Items And Titan Output

Sword and Shield [Game Options](Game-Options) controls stock starting values and hidden selections separately from this native gameplay menu. [Held Item Chance](Held-Item-Chance) controls per Pokemon item rates. Both can be composed into the native package, but the installed package contains a separate combined executable. After applying or restoring either standalone policy, refresh this editor and upgrade its package. Editing the standalone Output Root does not update an already installed copy automatically.

Scarlet and Violet [Titan Swapper](Titan-Swapper) is incompatible with native Gameplay Options. Both require ownership of the supported compiled script, and a complete combined package is not supported. The editor blocks that combination rather than overwriting one feature with the other.

## Important Limits

- The Native Gameplay Menu remains Beta while emulator and physical-console runtime testing is completed for every supported game and build.
- Generated executable output is locked to the exact supported game build. Remove the package before updating the game, then regenerate it only after KM Editor supports the new build.
- Only one installation-target layout may exist for a title at a time.
- The controls cover only the verified award paths listed above. A visible setting is not a global rule for every possible Experience source.
- Unknown changes inside protected hooks or owned code regions remain blocked. KM Editor does not guess how to merge foreign executable code.

See also [[ExeFS Patches]], [[Editing Workflow]], and [[Output Safety And Recovery]].
