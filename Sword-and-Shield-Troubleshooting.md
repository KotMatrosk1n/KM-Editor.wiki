# Sword And Shield Troubleshooting

Start with the symptom you can see. Avoid deleting output or replacing whole files until you know which layer owns the problem.

Most problems become easier to isolate when you separate the four layers involved:

```mermaid
flowchart LR
    A["Clean base input"] --> B["KM Editor project view"]
    B --> C["Generated Output Root"]
    C --> D["Active mod layer in game"]
    E["Another mod or runtime script"] --> D
```

If the project view is wrong, inspect selection, base paths, output paths, and validation. If the generated file is wrong, inspect the staged plan and ownership diagnostics. If the generated file is correct but the game is unchanged, inspect the active mod layer and competing files. If the file loads and a value is still replaced, inspect runtime script or AI ownership.

```mermaid
flowchart TD
    A["What is wrong?"] --> B{"Project will not validate"}
    A --> C{"Editor data is missing or stale"}
    A --> D{"Output applies but game is unchanged"}
    A --> E{"Advanced feature is blocked"}
    B --> F["Check game, clean base paths, Output Root, and file diagnostics"]
    C --> G["Validate Paths again, then reopen the editor"]
    D --> H["Confirm written files and active Output Root; inspect conflicts"]
    E --> I["Check build identity, dependency status, and owned-byte conflicts"]
    F --> J["Use the first specific diagnostic, not the later cascade"]
    G --> J
    H --> J
    I --> J
```

## Project Will Not Validate

**Symptom: Base RomFS or Base ExeFS is missing or unsafe**

- Confirm each path points to the folder itself, not its parent.
- Keep Base RomFS, Base ExeFS, and Output Root separate.
- Do not use a generated output folder as clean base input.
- Confirm Sword is selected for Sword files and Shield for Shield files.

**Symptom: Output Root is rejected**

- Choose a writable folder that is not inside either base folder.
- Close another program that may have the target file locked.
- If you changed the root, press **Validate Paths** before reopening editors.

Read the first project diagnostic carefully. Later missing-file messages are often consequences of the first bad path.

**Example: an editor opens with the other version's records**

Check the selected game before changing files. A correct-looking folder is not enough because each version uses its own data formats and executable layouts. Select the intended game, validate, then reopen the editor.

## Editor Shows Missing, Old, Or Wrong Records

**Symptom: the editor still shows data from the previous Output Root**

Run **Validate Paths** after changing the root. KM Editor rebuilds the project graph and clears retained editor data during validation.

**Symptom: a record, condition, form, item, or move is absent**

- Confirm it exists in the selected game's loaded files.
- Some selectors intentionally hide placeholder, unusable, out-of-game, or unsafe values.
- Wild Encounter condition tabs appear only when that version has a real nonempty vanilla table.
- A field may be visible but read only when its storage or runtime ownership is not safe.

**Symptom: opening several editors increases memory use**

KM Editor retains a limited set of recent workflows for responsive switching and evicts older clean payloads. Sword and Shield also has its own selectable persistent cache family, including the verified Placement catalog in supported modes. Its cache is separate from Scarlet/Violet and Legends Z-A. Check the selected family's mode and current size in [[Settings]], and clear only that family when its diagnostics indicate stale or unreadable cache data. If memory does not settle after leaving large editors or changing projects, record which editors were opened and report it.

## Edits Are Slow Or Do Not Stage

**Symptom: Stage takes a long time**

- Wait for any background load or output operation to finish.
- Large Placement data can take time on first open; later field staging uses compact updates.
- Do not click the action repeatedly. Busy buttons are disabled while a request is active.

**Symptom: one bad field prevents every requested change**

Atomic editors reject the whole requested batch so they cannot leave a partial pending record. Fix the field named in Diagnostics, then stage again.

**Symptom: the draft remains after staging**

A draft clears only after KM Editor accepts the exact field and value. Review Diagnostics; a stale or mismatched result is not treated as success.

## Output Applied But The Game Is Unchanged

**Symptom: Changes reports written files, but behavior stays vanilla**

- Confirm the active mod points to the same Output Root shown in KM Editor.
- Check that the expected `romfs` or `exefs` path exists under that root.
- Make sure another mod with higher priority is not replacing the same file.
- Reopen the editor after apply and confirm the output layer is detected.

**Symptom: a Placement value returns to its old value**

The object may be controlled by a script or AI after Placement loads. KM Editor locks known runtime-owned fields, but an unmapped object can still have external behavior. Test stored Position X, Y, and Z values separately. Rotation Y and item-pool fields are editable only where the selected record stores them. Scale and other rotations are not general-purpose editable fields. Report the exact object ID when runtime behavior wins.

**Symptom: text changed but gameplay did not, or gameplay changed but text did not**

Text and gameplay records are separate. Update both workflows when the visible description or dialogue must match a data edit.

**Example: a move shows the new power but old description**

The move-data output is loading, while the message entry is either unchanged or replaced by another output layer. Inspect the move in [[Moves Editor]], then locate the corresponding message in [[Text Viewer]]. Treat the two files as separate evidence instead of restaging the same move repeatedly.

## Mod Merge Or File Conflict

**Symptom: Mod Merger says Needs Choice**

Sources supply different supported field values or complete files. Choose the value or file to keep, then review again. Advanced can combine independent supported edits against matching original data; unknown binary formats do not receive arbitrary byte range merging.

**Symptom: Advanced cannot find an original file**

Select the matching original files in Mod Merger. A missing original data file receives Basic comparison with a warning, so differing values can require more choices. Complete executable image comparison requires matching original ExeFS data.

**Symptom: 60FPS timing changed after a merge**

Review which sequence, camera, animation or executable setting was selected. Keep the complete intended timing configuration coherent. Supported cheering outcome edits preserve independent timing, while conflicting complete assets require a deliberate choice. See [60FPS Patch](60FPS-Patch).

**Example: Advanced reports one field conflict and several automatic merges**

The automatic entries are supported independent changes that can coexist against the original data. The conflict means sources changed the same field differently. Resolve that choice and review again; source order does not silently decide it. See [Mod Merger](Mod-Merger) for package selection and complete file limits.

## ExeFS Or Hook Feature Is Blocked

**Symptom: status is `foreign` or `blocked`**

- Confirm the selected game matches the executable build.
- Check whether another mod changed the same owned bytes or build-specific patch file.
- Do not force-install or replace the whole executable.
- Use the conflicting feature's own uninstall action when KM Editor recognizes it.

**Symptom: Royal Candy or Starting Items cannot stage**

- Install or repair [[Bag Hook]].
- Royal Candy requires slot 1; Starting Items uses slots 2 through 20.
- A conflict slot must be repaired before KM Editor will overwrite it.

**Symptom: a vanilla Exp. Candy XL source grants Royal Candy**

Stage the current Royal Candy installation again to refresh all 29 verified acquisition substitutions. If staging reports a foreign or custom value, keep that Output Root as a backup and resolve the conflicting source instead of forcing the write.

**Symptom: uninstall removed the feature but not its effect on the save**

Executable and script cleanup cannot reverse items or progression already stored in a save. Restore a backup when you need to undo save-side consequences.

**Example: removing IV Screen while Catch Cap is installed**

Use IV Screen's own uninstall action. A recognized current executable lets KM Editor restore the IV Screen ranges while preserving Catch Cap. If the IV Screen range is foreign, stop at the ownership diagnostic; replacing the whole executable could also erase the valid Catch Cap output.

## Editor-Specific Checks

Version 2.6.4 fixes the missing Marnie Wyndon Boosts navigation entry and false executable compatibility errors caused by valid code growth, including supported 60FPS output. Vanilla output and compatible edits without FPS remain supported. If generated output is deleted or recreated after staging, run Review again before Apply. An older review remains invalid once its files change.

For a legacy Gym Uniform Removal patch, use Stage Install, Review and Apply in 2.6.4 or later to refresh the patch address. See [[Gym Uniform Removal]] for the exact output and ownership details.

| Symptom | First check |
| --- | --- |
| Wild encounter validation fails | Probability total, empty weighted slots, and min/max level order |
| Raid change affects many dens | Reward or battle table coverage summary |
| Gift, trade, or static event does not trigger | Event script and progression conditions |
| Move behavior changed but description did not | Matching [[Text Viewer]] entry |
| Shiny Rate does not affect one encounter | That encounter's separate shiny-lock rule |
| IV Screen ignores Hyper Training | Reinstall with the current editor to migrate recognized older raw IV output. Trained stats should show 31. |
| Catch Cap changes the card but not capture | Reapply current output to upgrade an old display-only patch |
| NPC reward is not listed | It is not a confirmed fixed item-grant script cell |
| Dynamax Adventures option is missing | Row storage or conservative normal-route safety filter |

## When To Report A Bug

Include:

- Sword or Shield.
- The editor and record label or ID.
- The first diagnostic and any KM error code.
- Whether the source was Base or Output Root.
- What you changed, what the plan said it would write, and what happened in game.

Do not post private project paths or copyrighted game files. See [[Error Codes And Diagnostics]] for reportable error messages.

## Starting Options Or Held Item Chances Look Unchanged

Game Options sets starts, not a forced reset of every visible existing save choice. Off remains player selectable unless Hide is checked. A hidden saved value falls back to the configured start. See [Game Options](Game-Options) before diagnosing an existing save as unchanged output.

For [Held Item Chance](Held-Item-Chance), confirm the species and form, whether custom rates are enabled, duplicate or empty slots, and any explicit encounter item override. If Gameplay Settings is installed, refresh and upgrade that separate package after changing either policy.

After a desktop update, existing 60FPS output needs its configuration reapplied to receive the list scrolling input correction. Keep both the required executable and selected timing groups active.
