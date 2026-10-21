# Project Setup

Project Setup tells KM Editor which game files are trusted as the clean base and which folder is allowed to receive mod output. Editors stay locked until those paths describe one valid project.

Basic [Mod Merger](Mod-Merger) is available from Tools before project validation for Sword, Shield, Scarlet, Violet, and Legends Z-A, and does not require an original dump. It is not available for Legends Arceus. Advanced uses matching original files, with compression support where required. The project setup requirements below apply to ordinary game data editing.

## What You Need

| Path | Required | Purpose |
| --- | --- | --- |
| **Base RomFS** | Yes | Clean game data used for validation and as the fallback source for records. |
| **Base ExeFS** | Yes | Clean executable files used for game identification and supported executable patches. |
| **Output Root** | Required for editor workflows and output | The mod folder KM Editor reads above the base and writes back to. |
| **Save File** | No | Used only by viewers and tools that inspect save data. |
| **S/V or Z-A support folder** | Yes for Scarlet, Violet and Legends Z-A | Required external support selected by the user. Missing or invalid support blocks editor access and produces Project Setup diagnostics. |

Regular users do not need .NET, Node.js, Rust, Git, or a separate command-line backend. The Windows installer includes the application components KM Editor needs.

## Keep Base And Output Separate

```mermaid
flowchart LR
    A["Clean Base RomFS and ExeFS"] --> C["KM Editor project"]
    B["Existing Output Root"] --> C
    C --> D["Editors show the effective records"]
    D --> E["Reviewed output returns to Output Root"]
```

The base folders should remain clean. The Output Root is the editable layer. If the Output Root already contains a record, KM Editor shows that layered version and labels its source. Otherwise it falls back to the clean base.

Do not select the clean dump itself as the Output Root. That defeats the safety model and makes conflicts much harder to untangle.

### Source Precedence Is Per File

KM Editor chooses the effective source separately for each supported file. One editor can therefore load an existing loose output file while another still reads its clean base source.

```mermaid
flowchart TD
    A["Editor requests a virtual file"] --> B{"Supported loose output exists?"}
    B -->|"Yes"| C["Read Output Root copy"]
    B -->|"No"| D{"Loose base copy exists?"}
    D -->|"Yes"| E["Read loose base copy"]
    D -->|"No"| F["Read supported base archive"]
    C --> G["Show record and source layer"]
    E --> G
    F --> G
```

For example, an Output Root may already contain a custom move table but no custom item table. Moves loads from output; Items falls back to base. Applying an item edit does not flatten the entire project into one newly generated tree. It writes the reviewed item targets and leaves the existing move output alone.

## Validate Paths

Press **Validate Paths** after selecting a game or changing any project path. Validation checks that:

* Required base and support folders exist. A configured Output Root may be missing; Apply creates its required directories.
* The base data matches the selected game.
* Required game files are present.
* The Output Root can be used for the selected project.
* Read only and editable workflow health can be determined safely.

Sword and Shield are identified separately. A Shield ExeFS does not validate as Sword just because the folder structure looks familiar.

Scarlet, Violet, and Legends Z-A require the clean RomFS archive pair below:

```text
arc/data.trpfd
arc/data.trpfs
```

If validation fails, read the path status and Diagnostics panel before changing anything else. A precise missing file message beats randomly moving folders around until the button changes color.

## Health Summary

After validation, Project Setup reports whether read only workflows and write workflows are enabled.

| State | What it means |
| --- | --- |
| Read only enabled | The clean base project is valid, but no accepted writable Output Root is available, so editor write workflows remain unavailable. |
| Write workflows enabled | The project is ready to stage and apply supported edits. |
| Disabled | One or more required paths failed validation. Check the status beside each path. |

Scarlet, Violet and Legends Z-A editors require the support folder to validate alongside the base paths. Beta Editors also require their setting to be enabled. Remembered paths or a saved Beta preference alone do not make editor groups visible.

Read only analysis uses the last accepted project health snapshot. When an optional Output Root or its initial metadata layout is unavailable before source observation begins, analysis can continue from sources whose revision it can verify. This does not silently discard a readable output layer: check the source shown by the tool. An active output lock, a failed source read, unresolved recovery, or a later safety failure is still blocking. Write and recovery actions remain unavailable until their complete output checks pass. Automatic recovery checks run only for an editable project with matching valid Base and Output Root paths.

## Deleted Generated Output

Deleting output files, RomFS or ExeFS subfolders, or the configured Output Root is supported. Editors use surviving readable output and vanilla fallback. Apply creates only the files required by the current pending edits. It does not replay deleted saved edits from History. Invalid base data, malformed surviving output and changes after Review still require correction or a fresh Review.

## Creating An Output Root

If Output Root is blank, **Create Output Root Folder** can create a correctly named project folder after the base paths validate. Base RomFS and Base ExeFS must be sibling folders for KM Editor to choose that location safely. If you already selected an output folder, the button stays unavailable so it does not silently replace that choice.

Use **Open Output Root** when you want to inspect the generated file tree after applying changes.

## Changing A Project

Opening a game from the [[Welcome Hub]] restores its saved paths but waits for **Validate Paths** before loading game data or preparing caches. A configured badge in the hub is not a new validation result.

| Action | What KM Editor does |
| --- | --- |
| Change game | Restores that game's remembered paths, then requires validation. |
| Change Base RomFS or Base ExeFS | Requires validation; validation clears project-scoped data and reloads the project. |
| Change Output Root | Requires validation; validation reloads editors from the new layered project. |
| Use **Switch and Revert** inside an editor | Discards the current draft or session but keeps the validated project open. |
| Clear a game data cache | Removes disposable cached data. Pending edits and dirty drafts remain protected. |

Paths are remembered separately for each supported game. Remembered does not mean validated forever. KM Editor checks again when the active project identity changes.

Existing output remains editable after app updates and changes to source or support folders. Select the same exact game and Output Root, correct the paths, then validate to read the current project. Prior configuration identifiers do not invalidate that output's ownership, [[History]], or checkpoints.

The validated identity binds the selected game, clean sources, effective output layer, and supported file graph. Editors reuse that identity until you deliberately validate a changed project. This avoids one page reading an old folder while another page reads a new one.

## Output Profiles And Project Relocation

[[Workbench]] can save private output profiles for frequently used project layouts. Activating a profile is treated as project relocation, not as a casual text-field change. KM Editor previews the new paths, current project identity, output state, and private workspace documents before applying the switch.

The dedicated relocation flow for moving private workspace documents requires a new or safely empty Output Root when project identity changes. This is separate from correcting paths for an existing output in Project Setup. Supported private notes, saved views, drafts, and research annotations move only through the reviewed relocation flow; an ordinary support-folder correction does not require discarding output or history.

Resolve any [[Output Safety And Recovery]] blocker before relocation. A failed move keeps the original project authoritative and removes only destination private documents that the failed operation can prove it created.

## Analysis Tools

After a project is validated, Project Setup is the single place that shows **Project data cache** and **Analysis Tools** status. The two pipelines are independent and report backend-completed units rather than animated estimates.

Cache checking, cache warmup, shared semantic data, and individual analysis systems can advance in parallel when their dependencies allow it. Preparation continues in the background when you leave Project Setup. Opening Workbench or switching tools does not restart completed work.

A validated project or source change, cache setting change, explicit cache clear, or completed output revision can start a new preparation scope. Ordinary navigation and pending editor drafts do not invalidate the completed shared source data.

Cache settings are separate for Sword/Shield, S/V, Z-A, and PLA. See [[Settings]] for cache limits and the Minimal, Balanced, and Performance modes. A ready data cache does not imply that every Analysis Tool has a provider for the selected game.

## Output Choices

Sword and Shield and Legends Arceus normal editors write standalone LayeredFS output.

Scarlet, Violet, and Legends Z-A normal editors offer these choices on [[Changes and Apply]]:

| Output button | Use it when |
| --- | --- |
| **Output as Standalone** | You want a normal LayeredFS mod folder. KM Editor also updates the archive descriptor when loose files must override archive content. |
| **Output for Trinity Mod Manager** | You are packaging the result for Trinity Mod Manager. |
| **Output for Trinity Bypass** | Your target setup uses Trinity Bypass compatible data output. |

Self-contained advanced editors use the stage, review, and apply flow shown on their own page. Their output rules should not be treated as interchangeable with normal shared-session output.

## Legends Arceus Setup

PLA requires matching version 1.1.1 Base RomFS and Base ExeFS, including the supported `main`, plus a separate Output Root. Loose table editors and audio browsing do not require Oodle. Wild Encounters, Outbreaks, Space Time Distortions, Weather, and selected Pokemon model preparation require a PLA support folder containing `oo2core_8_win64.dll`. Changing that support path does not discard existing output or History.

PLA writes standalone `romfs/` resources and, for Type Chart, `exefs/main`. It does not use the S/V and Z-A archive pair or Trinity output modes. See [Legends Arceus Overview](Legends-Arceus-Overview) and [PLA Data Cache](Legends-Arceus-Data-Cache).

## Game Guides

* [[Sword and Shield Overview|Sword-and-Shield-Overview]]
* [[Scarlet and Violet Overview|Scarlet-and-Violet-Overview]]
* [[Legends Z-A Overview|Legends-Z-A-Overview]]
* [Legends Arceus Overview](Legends-Arceus-Overview)

## If Setup Will Not Validate

Open the troubleshooting page for the selected game:

* [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]]
* [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]]
* [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
* [Legends Arceus Troubleshooting](Legends-Arceus-Troubleshooting)
