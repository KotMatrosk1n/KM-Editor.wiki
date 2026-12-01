# Gameplay Settings

Gameplay Settings adds controls to the game's own menu on supported builds. Use it to set how your party gains experience, set a level cap, or adjust wild spawn limits in Scarlet and Violet. Confirm your changes in the game menu to keep them for the next launch.

Sword and Shield prepares shared game files in Output Root. [Camera Hook](Camera-Hook) separately installs emulator settings support; users copy their game output to the mod installation. Scarlet and Violet can stage the feature directly in Changes. Legends Z-A and existing Scarlet and Violet installations use the direct emulator or Console package flow below. Base ExeFS and Base RomFS remain unchanged.

## Scarlet And Violet Project Output

Use this workflow for a Scarlet or Violet 4.0.0 project.

1. Validate your project in [Project Setup](Project-Setup) and select your output mode.
2. Open **Advanced Editors > Gameplay Settings** and choose **Enable**.
3. Review and apply the staged edit in [Changes](Changes-and-Apply).
4. Install the resulting mod for the selected edition and open **Options** in game. Confirm your choices in Options to keep them for the next launch.

| Control | What it changes |
| --- | --- |
| Level Cap | Limits level gains from normal battle experience, Rare Candy, and Exp. Candy. Candy cannot raise a pokemon above the selected cap. |
| Experience Rate | Scales normal battle experience. |
| Experience Share | Controls whether eligible party members that did not participate gain experience from normal battles. |
| Wild Spawn Limit | Sets the base number of active wild spawns. The game still applies area and encounter rules. |

Standalone writes the native mod to the project's `exefs/` and `romfs/` layers. Trinity Mod Manager writes its packing input under `trinity-mod-manager-romfs/` and keeps the executable files in `exefs/`. Trinity Bypass requires the matching 4.0.0 Bypass files in Output Root, keeps its loader and metadata, and uses `exefs/subsdk8` and the existing `romfs/arc/data.trpfd` for Gameplay Settings. See [Scarlet and Violet Troubleshooting](Scarlet-and-Violet-Troubleshooting#output-was-written-but-has-no-effect) for output guidance.

To remove the feature, choose **Disable**, then review and apply it in Changes. Use **Existing installations** for recognized older direct emulator and Console packages.

## Sword And Shield Menu Location

In Sword and Shield, open **X > Options** for Experience Share, Experience Rate and EXP Level Cap. These controls use the normal Options navigation and save behavior. The other game families retain their own supported menu integration.

Upgrading a recognized older package removes the old owned PC menu components and preserves saved gameplay values. Modified or foreign files remain protected. A failed gameplay settings save keeps the drafts available rather than reporting success, and Restore Defaults restores vanilla gameplay values before stock options.

## Supported Builds

| Game | Supported build | Experience Share | Experience Rate | Supported EXP Level Cap |
| --- | --- | --- | --- | --- |
| Sword and Shield | 1.3.2 | Battle and catch recipients that use the verified retail Share decision | Final battle and catch awards after the retail calculator and modifiers | Final battle and catch awards on the same verified path |
| Scarlet and Violet | 4.0.0 | Eligible nonparticipants in normal battles | Experience from normal battles | Normal battle experience, Rare Candy, and Exp. Candy for project output. Older direct packages cover normal battle experience. |
| Pokemon Legends Z-A | 2.0.2 | The two verified battle award builders and their retail participant checks | Final award accumulation on both verified battle paths | Final recipient totals on both verified battle paths |

The selected edition must match its own exact executable profile. A supported version number is not enough when the executable identity, layout, or protected bytes differ.

## Scarlet, Violet, And Legends Z-A Install Or Refresh

Use this flow for Legends Z-A or under **Existing installations** for a recognized older Scarlet or Violet package.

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

These controls describe Sword and Shield, Legends Z-A, and the older direct Scarlet and Violet packages. See [Scarlet And Violet Project Output](#scarlet-and-violet-project-output) for the current Scarlet and Violet Options controls.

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

## Scarlet, Violet, And Legends Z-A Package Layouts

The layouts in this section apply to direct packages for Legends Z-A and older direct packages for Scarlet and Violet. Sword and Shield uses the shared Output Root flow described below. Choose an emulator data folder separate from the project Output Root and base sources. The folder must contain `mods` and `sdcard` for Ryujinx or Ryubing, or `load` and `sdmc` for Eden.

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

Unknown bytes, malformed output, an occupied native runtime slot, a protected region overlap, or an ambiguous legacy state blocks installation. Sword and Shield can recheck current compatible output even when an older ownership hash is stale, but it still requires complete recognized feature proof. KM does not guess which bytes are safe.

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

## Copied Native Installations

Supported Sword and Shield native installations can be recognized after their mod files or emulator settings are copied to another folder or computer. Inspection does not modify them. A complete verified match offers **Review registration**; apply that reviewed registration before using the normal editing, repair, or removal flow.

Registration checks the selected Base files, native module, executable edits, Options text, and applicable settings. It preserves the installed feature selection and saved choices, even when opened through another native editor. For example, registering copied standalone Battle Items does not add Camera Control or settings support. A settings file by itself does not establish that a native feature is installed.

Missing files, unknown native versions, damaged settings, conflicting records, and changes after Review remain blockers. Registration is not permission to adopt arbitrary mods or replace existing ownership.

## Stock Options, Held Items And Titan Output

Sword and Shield [Game Options](Game-Options) controls starting values and hidden selections, including supported installed camera and battle choices. [Held Item Chance](Held-Item-Chance) controls global and per Pokemon item rates. Both compose with shared native output. After applying or restoring a standalone policy, refresh and upgrade any separately installed package. Editing Output Root does not update a copied installation automatically.

Scarlet and Violet [Titan Swapper](Titan-Swapper), [IV and EV Screen](Scarlet-and-Violet-IV-And-EV-Screen), [Tera Blast](Scarlet-and-Violet-Tera-Blast), and TM material visibility edits compose with native Gameplay Options through their verified script regions and executable owners. Refresh and upgrade a separately installed package after standalone edits. Unknown transformations or changed protected instructions remain blocked.

## Important Limits

- The Native Gameplay Menu remains Beta while emulator and physical-console runtime testing is completed for every supported game and build.
- Generated executable output is locked to the exact supported game build. Remove the package before updating the game, then regenerate it only after KM Editor supports the new build.
- Only one installation-target layout may exist for a title at a time.
- Experience controls apply to the supported sources listed for each game and package type.
- Unknown changes inside protected hooks or owned code regions remain blocked. KM Editor does not guess how to merge foreign executable code.

See also [[ExeFS Patches]], [[Editing Workflow]], and [[Output Safety And Recovery]].

## Sword And Shield Shared Features

Gameplay Settings, [Camera Control](Camera-Control), and [Battle Items](Battle-Items) compose shared native output while keeping their feature selections independent. Preparing or removing one preserves the other installed features and compatible editor output. Camera Control adds only its camera choice; Gameplay Settings adds the three experience choices. Battle Items can operate independently without settings support.

Review game output in the project, prepare it under Output Root, and copy it to the game installation. Emulator delivery does not duplicate the settings journal in game output. Console preparation includes its journal for manual placement. [Camera Hook](Camera-Hook) reviews emulator settings installation and removal separately. Recognized older combined installations have a removal path before moving to this output flow.

After standalone edits, refresh and upgrade a separately installed package so it contains the current output. Existing saved values survive recognized upgrades. Unknown native changes, damaged receipts, or foreign settings block destructive replacement.
