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
| Apply history | Records output actions and their targets; the dedicated [[History]] page adds date/editor grouping and paged change details. |
| Checkpoints | Captures exact managed state and restores only when current ownership and conflicts allow it. |
| Support report | Produces a bounded report that avoids full local paths and source contents. |
| Project relocation | Previews a project path change, checks identity and output state, and moves only allowlisted private workspace data. |

## Understanding A Recovery Blocker

Recovery errors identify the condition that prevented the operation, such as invalid metadata, an incompatible game, conflicting transactions, a missing preserved copy, migration limits, a locked or inaccessible file, unavailable storage, or insufficient space. Follow the guidance for that condition. Older blocked markers may have no recorded reason and are reported as unknown.

For example, a missing preserved copy prevents safe reconstruction, while a locked file requires resolving access before retrying. Neither condition is repaired by deleting recovery metadata. Ownership and access checks still apply to every attempted recovery.

## Ownership And Preservation

KM Editor stores durable output metadata in a private application workspace separated by exact game and physical output location. History, ownership, checkpoints, and legacy Mod Merger records are not part of the installed mod payload. KM Editor migrates verified records and preserves unverifiable older records separately.

App updates and source or support-folder changes do not lock existing output to its old configuration. Its history and checkpoints remain available when using the same game and Output Root. A managed file is not removed merely because its path once appeared in history: cleanup and restore still recheck the current file, reviewed revision, and requested operation under the output lock.

For example, if a managed file was replaced by another tool after the checkpoint, its current hash no longer matches the reviewed precondition. Restore preserves the foreign version and reports a conflict instead of replacing it with the checkpoint copy.

Scarlet and Violet and Legends Z-A reviewed workflow output commits through one coordinated transaction, including multi-file and deletion-only plans. Durable committed or failed records preserve the evidence needed for recovery. Sword and Shield also coordinates writes through the shared output boundary; file ownership and reconstruction rules remain specific to each game.

For example, a standalone data edit that also needs an archive descriptor is one reviewed output operation. The data file and descriptor are not separate successful applies. If promotion is interrupted, use the recovery state to finish, roll back, or reconcile the operation before writing again. Do not delete recovery metadata to make the blocker disappear.

## Windows ownership and existing history

Use the same Windows account when switching between normal and administrator launches. KM Editor creates private metadata under the individual account. For a group-owned ownership file, history file, checkpoint manifest, or recovery journal, it verifies the contents against a private record for that output, game, and document.

Older group-owned records can lack this proof. KM Editor preserves an inactive workspace separately and starts new history. The mod files stay in place. Old unverified records cannot authorize removal or rollback. An unverified pending recovery still blocks Apply. Keep the workspace intact and generate a report from the error.

If Windows permits replacement of a reviewed file but denies changes to its access rules, KM Editor can keep a private rollback copy. It checks the size and checksum against the reviewed file before continuing.

## Editing After Output Deletion Or Replacement

A missing generated file is a normal editing state. KM Editor uses surviving readable output and vanilla fallback, then creates only the targets required by a newly reviewed edit. This also applies when the configured Output Root or its generated RomFS and ExeFS folders have been deleted. Deleted saved edits are not reconstructed from History.

For example, after deleting a generated trainer file, edit a trainer again and Review. Apply writes the current pending changes over vanilla while preserving unrelated surviving output. A readable replacement from another tool can become the current edit source; an old historical fingerprint alone does not forbid a new reviewed write.

Editing authority and cleanup authority differ. A new valid edit can update current readable data, while cleanup still needs proof that the current file belongs to the requested removal. Malformed sources, conflicting executable regions, active transactions and files changed during Review remain protected.

## Restored Pokemon In Copied Output

For Sword and Shield, [Update Asset](Restore-Missing-Pokemon#update-assets-without-removing-references) refreshes a restored Pokemon without removing its references in other editors. Matching restoration data can be read from copied output even when prepared files from the original computer are absent. Updating or rebuilding assets still needs the required local donor source.

Restoration includes its shared sound memory change and required model dependencies. It preserves unrelated owned output, and conflicting model edits require explicit resolution. Copying output does not authorize deletion of foreign files or bypass a source check.

## Shared Output Boundary

Normal Changes applies and supported advanced workflow writers coordinate through the same project output lock and recovery state. A writer cannot begin while another output operation owns that boundary, and completed writes invalidate prepared project analysis before it can be reused.

Read only analysis can proceed from valid source data when an optional Output Root is unavailable before observation starts. This does not authorize output, bypass an active lock, ignore a failed source read, or clear unresolved recovery state. Apply and recovery keep their full output checks.

## Project Relocation

The dedicated relocation tool revalidates the selected game, candidate paths, Output Root, and private workspace documents before moving those documents. Its identity-changing document move requires a new or safely empty destination. Correcting source or support paths for an existing output in [[Project Setup]] is a separate operation and preserves that output's history and checkpoints.

Only allowlisted private documents, such as supported drafts, personal state, and research annotations, can move with the project. A failed relocation compensates destination writes that it can prove it created and leaves the source state authoritative.

## Limits

FAT, FAT32, and exFAT output locations keep durable recovery journals in the private workspace while temporary working files remain on the output volume. Interrupted operations still use the same recovery workflow. Volume limits continue to apply, including FAT32's single-file size limit.

The current fingerprint contract proves file existence, primary-stream length, and SHA-256. Metadata-only changes such as alternate streams, extended attributes, or access-control changes are outside that content fingerprint.

Generic cleanup and checkpoint restore refuse provider-dependent output that cannot be reconstructed safely from ordinary managed files. A refusal is a preservation decision, not evidence that deleting the file manually is safe.

Related: [[Changes and Apply]], [[Project Setup]], [[Workbench]], and [[Error Codes And Diagnostics]].

## Merger Destinations And Long Paths

Mod Merger uses the shared history, ownership and recovery system for its chosen destination. Open **Output safety and recovery** from the merger to inspect that folder, then review again before exporting. Unrelated destination files remain protected when selected packages or layouts change. Valid long Windows paths remain usable for repeated writes and history; private metadata and linked paths still undergo the normal safety checks.
