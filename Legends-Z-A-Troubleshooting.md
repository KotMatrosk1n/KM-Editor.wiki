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

## Read The Failure At Its Boundary

Z-A diagnostics normally identify four different boundaries:

| Boundary | What it usually means | First response |
| --- | --- | --- |
| Source or availability | A required file, row, controller, or clean comparison could not be resolved safely. | Revalidate paths and read the editor's source state. |
| Field or relationship | The draft value is out of range or conflicts with another projected field. | Correct the local draft and stage again. |
| Reviewed plan | A source, dependency, destination, or ownership fingerprint changed after Review. | Reopen the editor and create a fresh plan. |
| Output | The reviewed result could not be promoted to the Output Root. | Check the exact target, access, and rollback message. |

For example, a stale-plan error is not repaired by repeatedly selecting Apply. The reviewed inputs are no longer the current inputs, so the safe recovery is to reload, inspect the new effective state, and review again. See [[Error Codes And Diagnostics]] for the stable incident-code model used by unexpected failures.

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

## Z-A Text Shows Too Few Lines Or The Wrong Language

Z-A Text has its own game-text language and source-category controls. It is not limited to KM Editor's interface language. Choose **All** to search every one of the selected language's 427 source tables, then use Previous and Next to move through 500-row result pages. The verified English inventory contains 76,810 editable lines.

If a language resolves to English, read the source diagnostic and confirm that the requested DAT/TBL language folder exists in the validated project. DAT stores editable values; TBL keys are read-only metadata. A line missing from a guessed Gym or Rival category is not necessarily missing from the editor, because Z-A categories follow source-file ownership rather than individual dialogue subjects.

## Game Dump Fails Or Leaves Unexpected Files

Read `manifest.json` only after a successful generation. Game Dump stages the complete selected run, promotes the manifest last, and attempts to restore every touched destination file if a category or promotion fails. If Windows blocks a restore, the run fails and KM Editor retains recovery copies for the affected transaction.

With a trusted schema-2 manifest for the same game, selected categories replace their prior files and only complete unselected categories are carried forward. A trusted snapshot for another game is replaced as a whole. Every selected category also overwrites its exact fixed output path when the previous manifest is absent or untrusted; those manifests cannot authorize deletion of other stale files they claim. Use a dedicated destination to avoid path collisions and whenever the folder should contain only the generated snapshot. For Z-A Text, confirm whether **All languages** or one explicit language is selected; the manifest's requested language, resolved language, fallback state, and fallback reason identify any substitution. The Scripted Bosses category should report 30 nested profiles, including the three dedicated follower profiles.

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

Use Dex Layout for exact moves and resizing, then review staged changes through the sidebar. A cross-Dex move or resize also requires a recognized current executable and matching clean base. Finish or discard unrelated pending work, validate Base ExeFS and the Output Root again, then read the Dex Layout source diagnostic.

TM numbers also require one complete assignment with exactly one owner for every supported number. Selecting an occupied number creates the reciprocal swap automatically. A damaged numbering table can be staged only when the complete result fixes every duplicate, missing, and out-of-range assignment.

## Ange Fight Is Unavailable Or Will Not Stage

Ange Fight needs verified Support Folder data and a writable Output Root. Validate the project again and read the source diagnostic. Ember is edited through the normal Moves Editor.

Review the staged edits in **Changes**, then choose Standalone or ZA Recomp to write the data members. A foreign, missing, or ambiguous source remains blocked rather than being overwritten.

## Boss Actions Are Missing, Locked, Or Shared

The Boss Actions panel appears only for a verified primary scripted-boss controller lineage. Support and follower rows can look boss-related without owning the primary controller, so they do not receive selector controls.

If an action is locked, read its state:

* timing-only movement helpers and script-only mechanics are intentionally read only;
* a selector can be editable only when its exact Normal, Plus, or Boss battle and timing target is verified;
* a broken active selector may be repairable when its immutable base owner is still exact;
* every one of the 27 primary profiles has a verified Battle Stage and HP Phase model, but Banette selector scheduling can still be unverified inside its two known HP bands.

Ordinary boss stages use HP Phase 1 above 50 percent and HP Phase 2 at or below 50 percent. Kyogre, Groudon, Rayquaza, and Darkrai use one full-health band in each chained form stage; Zygarde uses two 50/50 phases in each of three stages. If the panel shows a third HP phase, an unexpected threshold, or no stage model for one of the 27 profiles, reload the current project and keep the diagnostic for a bug report.

A shared-selector notice means the selector cell has more than one controller owner. One replacement must be valid for every owner and is applied globally. This is not a duplicate pending edit.

The four stored encounter moves do not control a primary boss's scripted action pool. Use the Boss Actions selector for controller actions and [[Moves Editor|Legends-Z-A-Moves-Editor]] for runtime battle or timing values.

## Boss Player Damage Is Read Only

Boss Player Damage requires an exact canonical Attack ID, matching current and verified base row shape, and at least one active bullet consumer. It is separate from Boss Move power. A move with no verified player-damage Attack row correctly shows no control.

Select Boss Move, read the descriptor below the disabled field, and check whether it reports a missing consumer, changed shape, or unavailable catalog. Do not substitute the Power field when your intended target is raw damage to the player.

## Temporary Partner Lucario Is Missing

The partner card is limited to the exact base Absol story fight and its verified level 28 partner row. It does not appear on the separate Gift Lucario or on a lookalike encounter. Revalidate the project and read the partner diagnostic; a changed or ambiguous identity remains blocked instead of being guessed.

If the card is present but a species, form, or item change warns about Mega Evolution behavior, that warning is about the fight's script contract. Restore the partner from its card when you want the exact supported vanilla fields.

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

## Pokemon Yield Bulk Action Is Blocked

Remove EXP Yield must be encodable through Z-A's signed EXP addend for every real Pokemon row. Restore EXP or EV Yield also requires a complete clean base table whose species and form identities match the effective rows.

Apply or discard Form changes before a yield restore. If Base EXP is the blocker, inspect projected base stats and Evolution Stage: both change the formula base and therefore the exact encodable Base EXP range.

## Restoration Gift Alpha Settings Will Not Save

Alpha chance and Alpha level bonus are editable only on supported fossil restoration gifts with whole-number stored values. Both controls accept 0 through 100. When Alpha chance is above 0, gift level plus Alpha level bonus must be at most 100.

Set Alpha chance to 0 to disable the Alpha result, or reduce level or bonus until the final Alpha level is valid. Other gifts preserve their Alpha data without exposing these controls.

## Trainer Meowstic Form Is Rejected

Trainer gender value **Random / species default** enables trainer-dependent Meowstic form selection. The stored form is then a placeholder and the active trainer actor chooses male or female at runtime.

With explicit Male, use male normal form 0 or male Mega form 2. With explicit Female, use female normal form 1 or female Mega form 3. KM Editor keeps explicit gender and form paired; a mismatched combination is rejected.

## Change Will Not Stage Or Validate

Read the field level diagnostic first. Common causes are an unavailable species, a missing referenced item or move, an invalid level range, conflicting direct use item behavior, an unsupported record layout, or a source row that no longer exists.

Cancel the failed edit, reopen the record from the validated project, and make the smallest change needed. Do not repeatedly validate a visibly malformed pending row.

## Gift Changes Validate But Final Review Fails

In KM Editor 2.5.8, a Gift Pokemon edit could cause final Review to report that it could not read current sources or output preimages even when those files were readable. The same defect blocked otherwise valid combined sessions containing a Gift edit. Update to 2.5.9 or later, stage the affected changes again, and Review.

Current releases distinguish invalid internal review metadata from missing, inaccessible, unsupported, or changed resources. Read the classified reason and affected relative file. **Needs fixes** means the final plan is blocked regardless of earlier successful editor previews. Preserve your base data and output history; a generic Review failure is not a reason to delete either. See [[Error Codes And Diagnostics]] for the recovery paths.

## Apply Is Disabled Or The Output Plan Is Incomplete

An existing Output Root that does not overlap either base path is required. Normal editor changes must validate before apply.

For Standalone output, the plan should contain the changed data files and the descriptor when applicable. Trinity Mod Manager and Trinity Bypass omit the descriptor. In ZA Recomp output, a supported executable edit adds a patch under the mod folder’s `exefs` directory. Stage edits in the Z-A editor, then open **Changes** from the sidebar to review and choose the output.

## Output Applies But The Game Does Not Use It

The most common cause is a layout mismatch:

* **Standalone** expects changed files under `romfs` plus its generated descriptor.
* **Trinity Mod Manager** expects RomFS relative files and no descriptor.
* **Trinity Bypass** expects files under `romfs` and no descriptor. Use this only when Trinity Bypass is already installed for the selected game.
* **ZA Recomp** expects the complete `za-recomp` folder as one mod. If it contains `exefs/km-editor-main.pchtxt`, enable **Code** for the mod.

Choose the layout required by the tool receiving the output. If layouts may be mixed, test with a fresh Output Root and keep the old root unchanged as a backup. Do not copy a descriptor between layouts.

Dex Layout is a hybrid exception when it changes the Regular boundary. Trinity Mod Manager RomFS source is placed inside `trinity-mod-manager-romfs/`, while the required `exefs/main` remains at the Output Root. Trinity Bypass output requires a compatible existing layered `exefs/main` so KM Editor can preserve that installation.

## Mod Merger Reports Conflicts Or Leaves Stale Files

Review selected packages and the reported field or file conflicts. Basic compares supplied data; Advanced uses matching originals to combine independent supported changes. Conflicts require explicit choices and another review. Unsupported structures and assets use complete file choices, and source order does not silently override them. See [Mod Merger](Legends-Z-A-Mod-Merger).

Use **Output safety and recovery** for the merge destination to inspect ownership and history. Later exports can clean up files that remain merger owned and unchanged. If another tool has modified those files, KM Editor preserves them and reports the conflict.

For an unresolved archive or descriptor problem, inspect the source and layout diagnostics, select compatible inputs, and review again. You can use a separate empty merge destination to check the result while preserving the current output. Basic does not require project validation; Advanced still requires the matching original comparison files where needed.

## Safe Recovery Checklist

1. Preserve the clean base project and make a copy of the suspect Output Root.
2. Create a fresh empty Output Root outside the base paths.
3. Validate paths and open the affected editor.
4. Apply one small, easily verified change in the correct output mode.
5. Reopen and verify the value in KM Editor before testing it.
6. Reintroduce older changes in small reviewed groups.

See also: [[Z-A Overview|Legends-Z-A-Overview]], [[Project Setup]], [[Settings]], and [[Changes and Apply]].
