# Changes And Apply

Changes is the final checkpoint for normal editor sessions. It shows what you changed, which files KM Editor plans to write, and whether the session is safe to output.

## Read The Page From Top To Bottom

```mermaid
flowchart TB
    A["Staged changes"] --> B["Review"]
    B --> C["Diagnostics"]
    B --> D["Output Plan"]
    C -->|Error| A
    D --> E["Choose output mode"]
    E --> F["Apply Result"]
```

### Edit Session

The summary reports:

* **Pending changes:** logical edits waiting in the session.
* **Target files:** files required by the current output plan.
* **Written files:** files reported by the most recent apply result.
* **Validation:** whether the pending set needs validation, is valid, or **Needs fixes** because validation or the current final Review blocks output.

Pending rows are grouped by their owning editor. Each row includes readable context plus stable record and field keys. Source information helps distinguish a record loaded from the clean base from one already owned by the Output Root. Use **Open** on a group to return to that editor.

Use the trash button to remove one pending change. Use **Cancel** only when the entire session should be discarded.

### Review

Review checks field ranges, record relationships, output ownership, and workflow-specific rules. It also builds the concrete output plan used by the output buttons. The progress strip moves from **Staged** to **Review** and then **Written** after a successful apply.

If you edit the session after review, choose **Review** again. A plan describes one exact pending set, not whatever happens to be in the list later.

Review also binds the plan to the current source files and output preimages. If either changes before apply, KM Editor blocks the write and requires **Review** again.

Successful per-editor validation or preview messages do not override a failed final Review. The combined plan must be applicable before output becomes available. This includes sessions that combine Legends Z-A Gift Pokemon with Pokemon, Trainers, Moves, Encounters, or Shops.

Review is also where logical edits become physical ownership. A field such as Base HP is useful to a person; the writer still needs the source record, target file, output layout, and exact structure that owns that value. Changes keeps both views available so you can reason about intent and output together.

### Output Plan

The plan names every target file and explains whether KM Editor will create, replace, or patch it. Validation initially builds the normal standalone plan. For Scarlet, Violet, and Legends Z-A, that plan may include an archive descriptor companion even when the visible edit belongs to one loose data file. Choosing **Output for Trinity Mod Manager** or **Output for Trinity Bypass** rebuilds the plan for that layout before apply; those layouts intentionally omit the descriptor.

Before output, check three things:

1. The record and new value are the ones you intended.
2. The target files belong to the feature you edited.
3. Another installed mod does not already own those files unless the workflow explicitly merges them.

### Worked Review

Suppose you stage a Scarlet or Violet Pokemon Base HP change. The pending row names the Pokemon and field. Review then resolves that operation to `avalon/data/personal_array.bin` and, for standalone output, may also plan the archive descriptor that makes the loose file active. Selecting Trinity Mod Manager rebuilds the same logical edit for its RomFS-relative layout and omits that descriptor.

```mermaid
flowchart LR
    A["Pokemon Base HP = 95"] --> B["Record and field identity"]
    B --> C["Personal data writer"]
    C --> D{"Selected output mode"}
    D -->|"Standalone"| E["Loose data plus descriptor plan"]
    D -->|"Mod Manager"| F["RomFS-relative data plan"]
    D -->|"Bypass"| G["Loose data without descriptor"]
```

This is why the output mode is part of review. The edit can stay the same while the physical plan changes.

### Diagnostics

| Severity | Meaning |
| --- | --- |
| Info | Useful context about the plan or result. |
| Warning | The plan may be valid, but you should understand the condition before applying. |
| Error | Output is blocked until the problem is corrected. |

After a successful apply, KM Editor removes the validation and preview diagnostics that belonged only to the reviewed plan. New information or warnings produced by the write remain visible. If the apply reports an error, the complete result stays visible so the failure does not lose its context.

Source verification failures show the classified reason, affected relative resource, and corrective guidance before technical details are expanded. Invalid internal review metadata is different from an unreadable source file: follow the named editor or resource guidance rather than assuming every source failure requires changing Project Setup. See [[Error Codes And Diagnostics]] for recovery examples.

## Combined Edits And Failed Output

Review checks the final combined values and resolves required dependencies across editors. An editor creating a shared output file within the transaction does not make another valid pending edit stale merely because its source layer changed. Actual source changes after Review still require another Review.

If Apply fails, pending edits and diagnostics remain, the obsolete Ready plan is cleared, and the progress stays at Review. Correct the named condition and review again. No failed result is presented as completed Written output.

## Output Buttons

| Game family | Available normal editor output |
| --- | --- |
| Sword and Shield | **Apply** writes standalone LayeredFS output. |
| Scarlet and Violet | Standalone, Trinity Mod Manager, or Trinity Bypass output. |
| Legends Z-A | Standalone, Trinity Mod Manager, Trinity Bypass, or ZA Recomp output. |
| Legends Arceus | **Apply** writes standalone RomFS and supported ExeFS output. |

**Output as Standalone** writes the normal LayeredFS result. **Output for Trinity Mod Manager** writes RomFS-relative files for that packaging workflow. **Output for Trinity Bypass** creates data output for a compatible bypass setup.

For supported Scarlet and Violet edits that combine data with executable changes, such as [Tera Blast](Scarlet-and-Violet-Tera-Blast), the executable remains at `exefs/main`. A mixed Trinity Mod Manager plan places its RomFS-relative payload under `trinity-mod-manager-romfs/`; package that inner content for the manager and install the separate executable output as directed. Changing output mode changes packaging, not the reviewed behavior.

Legends Arceus can combine loose tables, supported archive member changes, and Type Chart in one standalone transaction. It does not offer either Trinity output mode. After deleting generated output, review again and Apply the current pending edits; History is not replayed to recreate deleted customizations.

Stage edits on their Z-A editor page, then open **Changes** in the sidebar. Review the pending groups and choose the output your mod loader expects. The available layouts depend on the staged edits. Type Chart, Fashion Unlock, and Ange Fight support Standalone and ZA Recomp. A same-Dex move in [Dex Layout](Legends-Z-A-Dex-Layout) edits data. A cross-Dex move or resize also changes the executable.

**Output for ZA Recomp** creates one `za-recomp` folder in the Output Root. Its `romfs` folder holds data edits and `exefs/km-editor-main.pchtxt` holds supported executable edits when present. Add the whole folder to ZA Recomp as one mod and enable **Code** when it contains a patch. You can stage supported edits from existing Standalone or Trinity project files and choose ZA Recomp for the new output. Successive exports into the same destination retain compatible previously exported content.

## While Apply Runs

The Apply window shows the active step, elapsed time, and the current file as output is staged or written. The steps distinguish checking the reviewed plan, staging files, checking output and backups, writing, finalizing the transaction, and refreshing open editors.

Expand **Reviewed files** to see the plan while Apply runs. That list describes the files approved in Review. The Apply Result lists the completed writes and any final diagnostics.

## Output Safety

Successful output removes pending-validation and preview information from the completed result, including repeated messages from combined editor batches. Current apply instructions and warnings remain visible. Review failures retain their diagnostics so the failed operation can be understood.

Completed operations are also available on the dedicated [[History]] page. Changing a support folder or updating the app does not prevent further edits to the selected game's existing output.

Staged shop inventory removals can be undone individually on Changes. Undoing one removal preserves other removals, additions, replacements, and ordering; duplicate items are distinguished by their occurrence.

The compact Output Safety panel shows recovery state, integrity scans, reviewed cleanup, apply history, checkpoints, privacy-safe support reports, and project relocation. A healthy project keeps the panel collapsed. An unresolved recovery state expands it and blocks another apply until the interrupted operation is finished, rolled back, or reconciled.

Cleanup and checkpoint restore distinguish proven KM-managed files from unchanged base content, foreign edits, stale output, and conflicts. Every destructive action rechecks the reviewed output revision under the project lock. A file whose ownership or current fingerprint cannot be proven is preserved and reported instead of being removed or replaced.

See [[Output Safety And Recovery]] for the full ownership, fingerprint, recovery, checkpoint, and relocation model.

## Loading And Refresh Scope

Supported record edits load the selected records, other pending records, and their required dependencies during Stage and Review. A small edit in a project with many restored Pokemon does not make every installed restoration a source dependency. Shared settings and structural changes still include the complete scope needed to validate and preserve their containing files.

For example, changing three Sword and Shield trainer parties loads those trainers and the Pokemon assigned by the draft. Changing a class ball also includes the trainers sharing that class. The plan can still write a complete containing file while reading only the necessary editor projections. Changed reviewed sources and output preimages continue to block Apply.

After Apply, the active editor and workflows protected by pending edits or unsaved drafts refresh as needed. Partial responses merge changed rows while retaining unaffected records, options, and list completeness. Inactive workflows release their loaded data and load again when opened. Initial browsing of a complete catalog remains a complete load.

## After Applying

The Apply Result lists written files and any final diagnostics. Open the Output Root if you want to inspect the generated tree.

Applying again updates the files owned by the new plan. It does not clean unrelated files from the Output Root. That is intentional because the folder may contain other parts of your mod.

The Apply Result is a write receipt, not a promise that every mod in the folder is mutually compatible. Compare its written files with the reviewed targets. If a write fails, keep the complete result visible and correct the named condition before reviewing again.

## When The Button Is Disabled

An output button remains unavailable when:

* There are no pending changes.
* Review is still needed or running.
* Validation found a blocking error.
* A plan is being created or applied.
* The current project does not have write workflows enabled.

If none of those explanations fit, use the troubleshooting page for the selected game and include any Diagnostics text in your report.

Output details: [[Sword and Shield Overview|Sword-and-Shield-Overview]] · [[Scarlet and Violet Overview|Scarlet-and-Violet-Overview]] · [[Legends Z-A Overview|Legends-Z-A-Overview]]

Troubleshooting: [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]] · [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] · [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
