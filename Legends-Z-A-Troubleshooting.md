# Legends Z-A Troubleshooting

Start with the symptom you can see. Diagnostics and the Output Plan are safer guides than guessing at internal files.

```mermaid
flowchart TD
    A["What fails?"] --> B{"Paths validate?"}
    B -->|No| C["Check base paths and Support Folder"]
    B -->|Yes| D{"Can the edit be staged?"}
    D -->|No| E["Read editor validation and source state"]
    D -->|Yes| F{"Does apply succeed?"}
    F -->|No| G["Check Output Root and Output Plan"]
    F -->|Yes, but not seen| H["Check output layout and descriptor ownership"]
```

## Project Will Not Validate

* Base RomFS and Base ExeFS must be different, readable directories.
* Do not select a title root or place one base directory inside the other.
* The **Pokemon Legends Z-A Support Folder** is optional for project validation, but it must be configured for normal data editors and archive backed tools. Features that only inspect supported Base ExeFS data may remain available without it.
* Base-only validation can report read-only project health, but the current desktop workflow requires an existing Output Root before normal editor navigation and output are enabled. Keep it outside both base paths.
* Select **Validate Paths** after every path change and read the first blocking diagnostic.

Keep the base project clean. Existing mods belong in the Output Root, where supported layered files remain visible to the editors.

## Editor Shows Data From The Old Output Root

Choose the new Output Root and select **Validate Paths**. Z-A workflows reload from the newly selected root; changing games should not be necessary.

If data still looks wrong:

1. confirm the new root actually contains the expected layout;
2. cancel stale pending changes that were prepared for another root;
3. close and reopen the affected editor;
4. use **Settings > Clear Cache**, validate again, and retry.

The persistent cache contains base data only, so a stale Output Root usually points to an invalid layout, an old open workflow, or pending work rather than cached output.

## Editor Is Slow Or Cache Size Keeps Growing

Balanced mode is the normal choice. Performance mode keeps more recently used editor payloads and can grow as new editors are opened, up to its configured limit. Minimal mode trades disk use for more on demand loading.

Foreground edits, saves, and output take priority over warmup. If responsiveness remains poor, switch to Balanced, clear the cache, and validate again. Pending changes and dirty drafts are protected during cache cleanup and eviction, so keep or cancel them deliberately rather than expecting cleanup to discard them.

## Names Are Missing, Numbered, Or Overly Broad

KM Editor uses text and context from the active project. A numbered move, trainer, or item label usually means the matching text could not be resolved. A broad encounter or trainer label means the row is available but a more specific public label was not proven.

Check that both base paths belong to the same game dump, confirm that the Support Folder validates, and inspect the row's source information. Do not rename or delete source files to force a label.

## A Pokemon Name Or Pending Summary Turns Into Symbols

Do not apply a change whose display name expands into symbols or whose pending text grows each time validation runs. Cancel that pending row, validate with the current KM Editor build, and recreate one small edit.

Names in pending summaries are display labels. They should not rewrite numeric Pokemon data, and repeated validation should not mutate them. If the problem repeats, keep the Output Plan and diagnostics for a bug report and test with a fresh Output Root instead of applying the suspect row.

## Pokedex Numbers Or Personal Rows Look Corrupted

1. Cancel the affected pending change.
2. Keep the current Output Root unchanged as a backup.
3. Validate with the current KM Editor build and open Pokemon Data.
4. If a recovery warning appears, review the recovered values and apply one small Pokemon Data change. The corrected structure is written with that reviewed apply.
5. Test the repaired output and confirm both the regular and Hyperspace Pokedex views before restoring other edits.

If recovery is not offered or validation cannot prove the base comparison, select a fresh empty Output Root, validate it, and reapply known good edits. Never replace clean base data with damaged output.

## Pokédex Placement, Dex Layout, Or TM Number Will Not Stage

Pokédex placement is available only for a Pokemon marked **Present In Game** that already occupies a Regular or Hyperspace slot. Choose an occupied destination. Apply a pending **Present In Game** change first, then begin a separate placement swap.

If the placement control is unavailable, the loaded Pokédex contents may be incomplete, duplicated, or unsupported. Ordinary Pokemon edits remain available, but placement stays blocked until the complete mapping can be verified.

Dex Layout uses its own isolated session for exact moves and resizing. A cross-Dex move or resize also requires a recognized current executable and matching clean base. Finish or discard unrelated pending work, validate Base ExeFS and the Output Root again, then read the Dex Layout source diagnostic.

TM numbers also require one complete assignment with exactly one owner for every supported number. Selecting an occupied number creates the reciprocal swap automatically. A damaged numbering table can be staged only when the complete result fixes every duplicate, missing, and out-of-range assignment.

## Ange Fight Is Unavailable Or Will Not Stage

Ange Fight needs verified Support Folder data, a writable Output Root, and its own edit session. Finish or discard unrelated pending changes, validate the project again, and read the source diagnostic. Ember is edited through the normal Moves Editor.

The workflow uses Standalone output so its data members and descriptor can be reviewed together. A foreign, missing, or ambiguous source remains blocked rather than being overwritten.

## Spawner Count Changes Are Blocked

Overall Min Count cannot be greater than Overall Max Count. Weight is relative and does not need to total 100, but a zero Weight or zero Slot Max Count may prevent the selected slot from contributing a spawn.

Some sources omit Weight or count fields when they use a default. Those values remain read only because materializing them would change the source layout. Choose another mapped row or preserve the current value.

## Evolution Item Has The Wrong Name, Shows N/A, Or Does Nothing

* In Items Editor, confirm the exact item record has **Evolution item** enabled.
* Stage and apply that item change before testing it in game.
* In Pokemon Editor, select the same real item ID and name for the Use Item evolution.
* Remove and recreate any stale pending evolution row that still shows only an ID or `n/a`.
* Review validation for a conflicting item function or unavailable mapping capacity.

If unrelated items become selectable on Pokemon, stop using that output. Open Items Editor and look for a recovery diagnostic. Apply only after the intended item is enabled and unrelated item use values are shown as unchanged. Ambiguous damage is blocked rather than repaired automatically.

## Change Will Not Stage Or Validate

Read the field level diagnostic first. Common causes are an unavailable species, a missing referenced item or move, an invalid level range, conflicting direct use item behavior, an unsupported record layout, or a source row that no longer exists.

Cancel the failed edit, reopen the record from the validated project, and make the smallest change needed. Do not repeatedly validate a visibly malformed pending row.

## Apply Is Disabled Or The Output Plan Is Incomplete

An existing Output Root that does not overlap either base path is required. Normal editor changes must validate before apply.

For Standalone output, the plan should contain the changed data files and a descriptor. Trinity Mod Manager and Trinity Bypass output intentionally omit the descriptor and use different directory layouts. Dex Layout stages as an ordinary pending group and may add standard `exefs/main` to the plan. Ange Fight, Type Chart, and Mod Merger use their own apply pages and should not appear as ordinary pending rows.

## Output Applies But The Game Does Not Use It

The most common cause is a layout mismatch:

* **Standalone** expects changed files under `romfs` plus its generated descriptor.
* **Trinity Mod Manager** expects RomFS relative files and no descriptor.
* **Trinity Bypass** expects files under `romfs` and no descriptor. Use this only when Trinity Bypass is already installed for the selected game.

Choose the layout required by the tool receiving the output. If layouts may be mixed, test with a fresh Output Root and keep the old root unchanged as a backup. Do not copy a descriptor between layouts.

Dex Layout is a hybrid exception when it changes the Regular boundary. Trinity Mod Manager RomFS source is placed inside `trinity-mod-manager-romfs/`, while the required `exefs/main` remains at the Output Root. Trinity Bypass output requires a compatible existing layered `exefs/main` so KM Editor can preserve that installation.

## Mod Merger Reports Conflicts Or Leaves Stale Files

Review enabled source order; later incompatible sources win. Identical files and provably separate same length edits can merge automatically, but structural or overlapping changes require priority.

Keep the merger's ownership manifest with its output. On later applies it allows safe cleanup of files that are still merger owned and unchanged. If another tool has modified those files, KM Editor leaves them alone and reports the conflict.

For a confused archive or descriptor state, select a fresh empty Output Root and keep the current output unchanged as a backup. Validate the new root and apply one small known edit. Add other sources back only after that result works.

## Safe Recovery Checklist

1. Preserve the clean base project and make a copy of the suspect Output Root.
2. Create a fresh empty Output Root outside the base paths.
3. Validate paths and open the affected editor.
4. Apply one small, easily verified change in the correct output mode.
5. Reopen and verify the value in KM Editor before testing it.
6. Reintroduce older changes in small reviewed groups.

See also: [[Z-A Overview|Legends-Z-A-Overview]] · [[Project Setup]] · [[Settings]] · [[Changes and Apply]]
