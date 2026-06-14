# Gym Uniform Removal

Gym Uniform Removal is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It keeps the player in their current outfit during gym challenges and gym leader battles instead of forcing the gym uniform change.

The base ExeFS file is not modified.

## What It Changes

Gym challenges still run normally. The editor changes only the small executable handler that reports whether the gym uniform change succeeded.

```mermaid
flowchart LR
    A["Gym script starts"] --> B["Game asks to change outfit"]
    B --> C["Gym Uniform Removal handler"]
    C --> D["Reports success"]
    D --> E["Gym script continues"]
    E --> F["Player keeps current outfit"]
```

The practical result is simple: the game believes the uniform change completed, so it continues the gym flow, but the outfit does not actually switch.

## Target Output

Gym Uniform Removal writes a build-ID IPS32 patch into the LayeredFS output root:

| Game | Output file |
| --- | --- |
| Pokemon Sword 1.3.2 | `exefs/A3B75BCD3311385AEED67FBEEB79CBB7BF02F471.ips` |
| Pokemon Shield 1.3.2 | `exefs/A16802625E7826BF83B6F9708E475B912A9AB7DF.ips` |

The build-ID filename is required so the mod loader can match the patch to the exact executable build that is running.

KM Editor regenerates the IPS32 patch during apply instead of editing the generated `exefs/main` directly. That matters because other Advanced Editors, such as [[Catch Cap Editor]], [[IV Screen]], and [[Royal Candy]], may already own generated `exefs/main` byte ranges. A separate build-ID IPS patch lets Gym Uniform Removal apply to the loaded executable without rewriting or replacing those other hook outputs.

## Install Flow

```mermaid
flowchart TB
    A["Read clean or layered exefs/main"] --> B{"Build ID supported?"}
    B -->|No| C["Blocked"]
    B -->|Yes| D{"Selected game matches build ID?"}
    D -->|No| E["Blocked: wrong game"]
    D -->|Yes| F{"Gym uniform handler readable?"}
    F -->|No| G["Blocked: unknown bytes"]
    F -->|Yes| H["Generate build-ID IPS32 patch"]
    H --> I["Write IPS file to output exefs"]
```

On install, KM Editor:

1. Reads `exefs/main` to confirm the Sword or Shield 1.3.2 build ID.
2. Verifies that the selected project game matches the executable build.
3. Checks the gym uniform handler bytes so unknown executable edits are not overwritten blindly.
4. Generates the correct build-ID IPS32 patch for that game.
5. Writes the patch file into the output root under `exefs/`.

## IPS32 Patch Shape

The generated patch is intentionally tiny:

| Part | Meaning |
| --- | --- |
| `IPS32` | IPS32 patch header. |
| One 8-byte record | Writes the handler override at the Sword or Shield handler offset. |
| `EEOF` | IPS32 terminator. |

The payload makes the handler return success immediately:

```text
mov w0, #1
ret
```

Sword and Shield use different handler offsets, so KM Editor always chooses the offset from the detected build ID and blocks mixed-game projects.

## Status Detection

The editor can report:

| Status | Meaning |
| --- | --- |
| `available` | The supported handler bytes are present and KM can generate the IPS patch. |
| `installed` | The build-ID IPS32 patch is already present. |
| `readOnly` | The project can be inspected, but the output path cannot be edited. |
| `foreign` | An IPS file exists at the target build-ID name, but it is not a KM-owned Gym Uniform Removal patch. |
| `blocked` | The executable build, selected game, or handler bytes do not match what KM can safely handle. |

If KM finds an older refreshable Gym Uniform Removal IPS shape, staging install will replace it with the current IPS32 output.

## Uninstall Flow

Uninstall removes only the generated Gym Uniform Removal IPS file:

```mermaid
flowchart LR
    A["Stage Uninstall"] --> B["Review plan"]
    B --> C["Apply"]
    C --> D["Delete build-ID IPS patch"]
    D --> E["Other exefs/main hooks stay untouched"]
```

Uninstall does not rewrite `exefs/main`. That keeps [[Catch Cap Editor]], [[IV Screen]], [[Royal Candy]], and other generated executable hooks intact.

## Relationship To Other Hook Editors

Gym Uniform Removal is independent:

1. It does not require [[Bag Hook]].
2. It does not use Bag Hook slots.
3. It does not grant items or touch save data.
4. It does not edit RomFS files.
5. It can coexist with generated `exefs/main` output from Catch Cap, IV Screen, and Royal Candy.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If the outfit still changes, check that your mod loader is loading the output root that contains the build-ID `.ips` file under `exefs/`.

If staging is blocked, confirm that the selected project game matches the base ExeFS. Sword and Shield use different build IDs and different handler offsets.

If another IPS file already exists with the same build-ID filename, KM Editor will not overwrite it unless it recognizes it as Gym Uniform Removal output. Rename or remove unknown IPS files only when you know what created them.
