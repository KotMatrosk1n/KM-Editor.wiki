# Legends Z-A Mod Merger

Use [Mod Merger](Mod-Merger) to combine Legends Z-A mods from folders, ZIP, RAR or 7z archives. Basic works before project validation without an original dump. Advanced compares against matching original files. Compressed data may also require the compression support folder.

## Workflow And Choices

Add sources, select components when a package dialog appears, choose the game and a separate output folder, then review. Advanced combines independent supported edits; conflicting values require a choice. Source order does not silently override conflicts. Changing choices or inputs requires a fresh review before export.

The merger handles supported Pokemon, move, item, trainer, shop, text, Behavior and other registered data. Behavior sight, hearing and home range values can merge independently, while temperament tags stay together. Resources with unsupported sense entries use complete file choices. Textures, models, audio and unknown formats also use complete file choices.

For example, one mod can change hearing range and another sight range in the same supported Behavior resource. Advanced can preserve both. Two different temperament tag selections require one coherent choice; combining all tags could introduce competing temperaments.

## Layouts And Packed Data

Standalone, Trinity Mod Manager and Bypass layouts are available for compatible inputs. Standalone needs compatible descriptor data for loose overrides of packed content. Basic uses a supplied descriptor when available; Advanced can use the original. Bypass requires a separately installed compatible bypass.

Explicit direct Trinity imports preserve their resource directories, including Behavior paths and unknown directories in the selected payload. Packed Trinity data and descriptors remain paired, conflicting containers require a package choice, and packed inputs currently require Standalone output. The merger does not invent filenames for unnamed members or promise field comparison for every packed resource.

## Packages, Executables And Recovery

The [package dialog](Mod-Merger#bundled-and-optional-packages) handles optional components and author declared alternatives. Executable patches are supported under the shared guide's address and build rules; complete executable images require Advanced and matching original ExeFS data.

Output stays separate from sources. Removing packages or changing layouts cleans only reviewed, unchanged merger owned files. Open **Output safety and recovery** for destination history and checkpoints. Changes to the destination invalidate the previous review.

Related: [Mod Merger](Mod-Merger), [Package manifests](Mod-Package-Manifests), [Behavior](Legends-Z-A-Behavior-Editor), [Legends Z-A overview](Legends-Z-A-Overview).
