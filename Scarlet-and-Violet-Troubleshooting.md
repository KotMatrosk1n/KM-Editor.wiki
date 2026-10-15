# Scarlet And Violet Troubleshooting

Start with the symptom, then isolate one layer at a time. Do not replace or edit the clean Base RomFS or Base ExeFS while diagnosing a project.

The fastest checks are usually the selected game, source layer, reviewed target files, output mode, and final mod priority. Cache cleanup is useful for a replaced base archive, but it is not the first answer to an intentional loose Output Root override.

```mermaid
flowchart TD
    A["What is wrong?"] --> B{"Editor will not open?"}
    B -->|Yes| C["Check game, base paths, and Validate Paths"]
    B -->|No| D{"Data looks stale?"}
    D -->|Yes| E["Check source layer, Output Root, then cache"]
    D -->|No| F{"Applied output has no effect?"}
    F -->|Yes| G["Check output mode, plan, descriptor, and conflicts"]
    F -->|No| H["For Advanced Editors, verify build and Standalone output"]
```

## An Editor Is Missing, Disabled, Or Will Not Load

1. Confirm that Scarlet or Violet is selected and matches the project files.
2. Confirm that Base RomFS contains both `arc/data.trpfd` and `arc/data.trpfs` from the same clean game update.
3. Run **Validate Paths** and read every error or warning.
4. Confirm that Scarlet and Violet data support reports ready before opening a normal data editor.
5. For an Advanced Editor, also confirm that Base ExeFS contains a supported `main` build for the selected game.

If project diagnostics say Scarlet and Violet data support is missing, choose the external user-selected dependency folder in Project Setup and validate again. Keep that folder separate from Base RomFS and Output Root.

Do not combine the descriptor from one dump with the archive data from another. A pair can exist at the expected paths and still be invalid if its files came from different versions.

## Paths Validate But The Editor Shows Old Records

First read the selected row's source and layer label. A supported loose file in Output Root intentionally takes precedence over the Base RomFS archive.

* If you changed Output Root, run **Validate Paths**. Open editors should refresh their project backed data after validation.
* If the old value is from the output layer, use a separate clean Output Root to confirm the base state. Do not delete a shared output file until you know which other edits it contains.
* If the Base RomFS archive was replaced in place and base data is still stale, use **Clear Cache**, then reopen the editor.
* If only one editor remains stale, leave that page, reopen it, and compare its source path with the file listed in the output plan.

Output Root is not stored as persistent cache input. Clearing cache should therefore be a base source recovery step, not the first response to an intentional layered override.

## Cache Size Keeps Growing Or Loading Feels Slow

The cache grows toward its configured limit as more base paths are used. It should not grow without bounds.

* Use Balanced for the usual mix of responsiveness and storage.
* Use Performance when repeated decoding matters more than disk use.
* Lower the cache limit if storage is the concern. Older reusable payloads will be evicted.
* Let warmup finish in the background when practical. It yields to foreground editor work.
* Use Clear Cache to reclaim the cache or recover from a replaced base archive. Pending edits and generated output are not deleted.

Minimal mode avoids persistent archive caching, but repeated editor opens may do more work.

## Archive Or Compressed Data Cannot Be Read

For a Base RomFS project:

* Keep the complete clean archive pair together.
* Do not rename, recompress, or manually substitute one half of the pair.
* Confirm the files are readable and not partially copied.
* Revalidate after replacing either file.

For S/V Mod Merger sources:

* Folders, ZIP, RAR and 7z archives may contain direct data, installation folders or several selectable packages.
* Check review diagnostics for unsafe paths, unreadable entries, unsupported layouts or conflicting files.
* Standalone needs compatible descriptor data for loose overrides. Basic can use a supplied descriptor; Advanced can use the original. Packed data and its descriptor remain paired.

If a source opens outside KM Editor but not in the merger, unpack it to a folder and retry. This separates archive packaging trouble from the RomFS files themselves.

## A Pending Change Or Review Looks Wrong

Do not apply a change whose record name, field summary, ID, or target file does not match what you edited.

1. Remove the suspect pending row or cancel the session.
2. Reopen the source editor and confirm the selected record and source layer.
3. Make one small edit and validate again.
4. Apply only when the plan targets the expected files and review has no blocking errors.

Repeated review should not duplicate, expand, or mutate a pending edit. If it does, stop before apply and include the plan and diagnostics in a bug report.

## Placement, Static, Wild, Or Raid Data Looks Missing

Use the editor that owns the data:

* **Placement** edits visible item ID and quantity, hidden item pools, and rummaging pools. Coordinates, rotation, and scene identity fields are read only.
* **Static Encounters** edits Fixed Symbol and Coin Symbol Pokemon. Scene coordinates and unrelated scripts are not edited there.
* **Wild Encounters** edits existing condition slots. Check game, area, terrain, time, biome, and flag before concluding that a slot is absent.
* **Tera Raids** edits existing regional or event raid rows and their linked reward tables. A reward table may be shared.

Wild lot values are relative weights and do not need to total `100`. Static, wild, and raid editors do not add or remove their primary records.

## Output Was Written But Has No Effect

Confirm the selected output mode and inspect the output plan:

* **Output as Standalone** writes loose `romfs/...` files and a patched `romfs/arc/data.trpfd`.
* **Output for Trinity Mod Manager** writes RomFS relative files without a descriptor patch.
* **Output for Trinity Bypass** writes loose `romfs/...` files without a descriptor patch and assumes the bypass is already installed.
* Advanced executable editors write `exefs/main` and offer only **Output as Standalone**.

Then confirm that the generated folder is the one being loaded and that a later mod is not replacing the same file. A successful write only proves that KM Editor created the planned files, not that another mod cannot override them afterward.

For a normal data edit, the expected shape differs by mode:

```text
Standalone
  romfs/<virtual game path>
  romfs/arc/data.trpfd

Trinity Mod Manager
  <virtual game path>
  no descriptor patch

Trinity Bypass
  romfs/<virtual game path>
  no descriptor patch
```

An advanced executable editor instead writes `exefs/main` and uses only Standalone output. If the right file exists but has no effect, verify that this exact Output Root is installed and that no later source owns the same virtual path or executable.

## Two Mods Change The Same File

In [Mod Merger](Scarlet-and-Violet-Mod-Merger), conflicts require explicit choices. Advanced can combine independent supported fields against matching originals. Unknown formats and incompatible structures use complete file choices; separate byte changes alone do not prove a safe merge.

Use a dedicated output folder and inspect package selections, game detection and output layout before review. Only unchanged merger owned files qualify for cleanup. Executable patches are supported under the shared build and address rules, while complete executable images require Advanced and matching originals.

## Safe Recovery Sequence

When the cause is unclear:

1. Cancel suspect pending changes. Do not apply them for testing.
2. Back up the current Output Root if it contains work you need.
3. Keep Base RomFS and Base ExeFS untouched.
4. Select a clean Output Root and run Validate Paths.
5. Reproduce one small edit, validate it, and inspect every target file.
6. Apply that one edit with the correct output mode and test it alone.
7. Clear cache only if the base archive changed or base data still proves stale.
8. Uninstall Advanced Editor patches from their own pages so separately owned edits are preserved. Do not delete the generated `main` while another supported patch still uses it.

Once the isolated edit works, reintroduce other output in small groups. This makes the first conflicting file or source order visible without sacrificing the known good base project.

Return to [[Scarlet And Violet Overview|Scarlet-and-Violet-Overview]] for editor links and output mode boundaries.

## Titan Replacement Or Partner Problems

[Titan Swapper](Titan-Swapper) intentionally keeps the original story actor. Its battle replacement uses a separate actor for the chosen phase. Confirm the selected phase and edition. Supported native Gameplay Options can compose with it, but a separately installed package needs Refresh and Upgrade after standalone changes. Unrecognized custom compiled script changes remain blocked.

For Arven's five Titan partner teams, use supported base form lead changes and keep Terastallization disabled. A reviewed recovery of older KM owned output can accompany a different editor's Apply; inspect the additional targets. External modifications are not silently replaced. Full custom encounter behavior remains a Beta limitation.
