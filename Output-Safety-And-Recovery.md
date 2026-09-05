# Output Safety And Recovery

Output Safety helps KM Editor distinguish managed output from unchanged base content, foreign files, stale state, and unresolved recovery work. Open the panel from [[Changes and Apply]]. Healthy projects keep it compact; a recovery blocker expands it and prevents another write.

## Safe Workflow

1. Validate the project and confirm its Output Root.
2. Open **Changes > Output Safety**.
3. Resolve any recovery blocker before reviewing another apply.
4. Run an integrity scan when output was changed outside KM Editor or an earlier write was interrupted.
5. Preview cleanup, checkpoint restore, or project relocation before applying it.
6. Read preserved and conflicted entries as carefully as the entries selected for change.

```mermaid
flowchart TB
    A["Observed Output Root"] --> B{"Recovery required?"}
    B -->|Yes| C["Finish, roll back, or reconcile"]
    B -->|No| D["Integrity and ownership inventory"]
    C --> D
    D --> E{"Requested action"}
    E --> F["Reviewed cleanup"]
    E --> G["Checkpoint restore"]
    E --> H["Project relocation"]
    F --> I["Recheck under output lock"]
    G --> I
    H --> I
```

## Panel Tools

| Tool | Purpose |
| --- | --- |
| Recovery status | Shows whether an interrupted operation can finish, roll back, or needs explicit reconciliation. |
| Integrity scan | Compares managed entries with their recorded existence, primary-stream length, and SHA-256 fingerprint. |
| Reviewed cleanup | Removes only output whose ownership and current state are proven for the reviewed action. |
| Apply history | Records bounded project-scoped output actions and their owned targets. |
| Checkpoints | Captures exact managed state and restores only when current ownership and conflicts allow it. |
| Support report | Produces a bounded report that avoids full local paths and source contents. |
| Project relocation | Previews a project path change, checks identity and output state, and moves only allowlisted private workspace data. |

## Ownership And Preservation

KM Editor stores its output metadata in a reserved project namespace that is excluded from ordinary mod payload discovery. A managed file is not removed merely because its path once appeared in history. Cleanup and restore recheck the current file, reviewed revision, ownership, and Output Root under the project output lock.

For example, if a managed file was replaced by another tool after the checkpoint, its current hash no longer matches the reviewed precondition. Restore preserves the foreign version and reports a conflict instead of replacing it with the checkpoint copy.

Scarlet and Violet and Legends Z-A reviewed workflow output commits through one coordinated transaction, including multi-file and deletion-only plans. Durable committed or failed records preserve the evidence needed for recovery. Sword and Shield also coordinates writes through the shared output boundary; file ownership and reconstruction rules remain specific to each game.

For example, a standalone data edit that also needs an archive descriptor is one reviewed output operation. The data file and descriptor are not separate successful applies. If promotion is interrupted, use the recovery state to finish, roll back, or reconcile the operation before writing again. Do not delete recovery metadata to make the blocker disappear.

## Shared Output Boundary

Normal Changes applies and supported advanced workflow writers coordinate through the same project output lock and recovery state. A writer cannot begin while another output operation owns that boundary, and completed writes invalidate prepared project analysis before it can be reused.

Read-only analysis can proceed from valid source data when an optional Output Root is unavailable before observation starts. This does not authorize output, bypass an active lock, ignore a failed source read, or clear unresolved recovery state. Apply and recovery keep their full output checks.

## Project Relocation

Relocation revalidates the selected game, source identity, candidate paths, Output Root, and private workspace document versions. A move that changes project identity requires a new or safely empty Output Root. Existing ownership and history are not silently assigned to a different project.

Only allowlisted private documents, such as supported drafts, personal state, and research annotations, can move with the project. A failed relocation compensates destination writes that it can prove it created and leaves the source state authoritative.

## Limits

The current fingerprint contract proves file existence, primary-stream length, and SHA-256. Metadata-only changes such as alternate streams, extended attributes, or access-control changes are outside that content fingerprint.

Generic cleanup and checkpoint restore refuse provider-dependent output that cannot be reconstructed safely from ordinary managed files. A refusal is a preservation decision, not evidence that deleting the file manually is safe.

Related: [[Changes and Apply]], [[Project Setup]], [[Workbench]], and [[Error Codes And Diagnostics]].
