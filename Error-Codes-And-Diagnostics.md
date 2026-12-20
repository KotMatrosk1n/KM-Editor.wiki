# Error Codes And Diagnostics

KM Editor reports expected problems as diagnostics. Many known conditions also carry a stable semantic code, while unexpected failures add an incident fingerprint. Start with the message because it usually names the path, record, field, or output conflict that needs attention.

## What Each Identifier Means

| What you see | What it means | What to do |
| --- | --- | --- |
| Info diagnostic | Context about a valid plan or completed action. | Read it, then continue. |
| Warning diagnostic | The action may work, but a conflict or unusual condition needs review. | Confirm the source and output plan. |
| Error diagnostic | KM Editor understood the problem and blocked the action. | Correct the named path, value, ownership conflict, or project state. |
| Semantic code such as `KM-ZA-MOVES-TIMING-PROFILE-MISSING` | A stable identifier for a known condition or failure area. | Include it with the complete message when reporting a problem. |
| `KM-INCIDENT-*` fingerprint | An unexpected failure was converted into a reportable incident. | Include the fingerprint, semantic code when shown, and full message. |
| `KM-REQUEST-*` identifier | A bridge request correlation value, not an error code. | Include the request and response request IDs when they appear. |

Not every ordinary diagnostic needs a semantic code. The message remains the primary guidance. A semantic code stays stable when wording improves or the interface language changes, which makes repeated reports easier to group.

## Where To Look

Diagnostics appear beside the workflow that owns the action:

* [[Project Setup]] shows path and project health problems.
* [[Changes and Apply]] shows normal session, plan, and output problems.
* [[Output Safety And Recovery]] shows integrity, recovery, cleanup, checkpoint, and relocation problems.
* [[Workbench]] tools show coverage, stale-query, comparison, and guarded-navigation problems.
* Self contained advanced editors show their own staging and apply diagnostics.
* Import, export, merger, cache, and patch tools report inside their own page.

Record IDs, field keys, archive paths, and output paths stay visible because they are often the useful part of a report. A local path can reveal your account or folder names, so redact that prefix before posting publicly.

## Save A Sanitized Bug Report

An actual error offers **Generate Bug Report**, including startup and global errors. Select it to save a JSON report in KM Editor's local application data **Bug Reports** folder. After saving, **Go to Report** reveals the selected file in Explorer. Generating a report does not upload it.

The report includes bounded diagnostic and performance summaries, recorded change groups, output ownership history, and installed restoration identities and revisions. Private paths, names, edited values, and source or output file contents are excluded. Recorded history describes what KM Editor observed; it does not prove the current values or integrity of files later changed by another tool.

Missing or unavailable evidence remains explicit. Report generation has a bounded fallback when optional restoration inventory cannot be read. Attach the saved report when reporting a failure, together with the steps that led to it.

## Find the failed operation

Generate the report from the relevant error. The selected codes appear first, with the matching command when available. The report distinguishes a connection failure from an operation that returned an error. Check the error and warning counts, whether the plan was ready, and whether Apply committed, rolled back, or left recovery pending. A warning alone does not mean an operation failed.

The report can identify the game, output mode, mission, gift category, and hitbox type. It marks shortened lists and omits local paths, gift codes, and raw error messages.

| Identifier | What to check |
| --- | --- |
| `KM-ZA-MYSTERY-GIFT-REQUIREMENT-INVALID` | Select a valid mission type and number in Story progress. |
| `KM-ZA-MYSTERY-GIFT-RECEIVER-CONFLICT` | Check existing edits to `subsdk8` and `main.npdm` before replacing any files. |
| `KM-ZA-MISSION-POKEMON-PLACEMENT-MISMATCH` | Reload the mission and check the placement in the selected source and output. |
| `KM-ZA-MOVES-HITBOX-CONFLICT` | Review edits to the same bullet across moves and choose one value. |
| `KM-SWSH-ITEM-EVOLUTION-PATCH-CONFLICT` | Review other executable edits affecting the item evolution check. |
| `KM-SWSH-RESTORATION-BEHAVIOR-UNAVAILABLE` | Check the encounter behavior source for the affected form. |
| `KM-SWSH-RESTORATION-SOUND-BANK-TOO-LARGE` | Review the restored sound set and the bank limit before applying again. |
| `KM-MODEL-MESH-VALIDATION-FAILED` | Open Validation and inspect the affected mesh before staging it. |
| `KM-CHANGE-PLAN-STALE` | Review the current output again before applying. |

## When Final Review Fails

An editor's valid pending-change message proves its field checks passed. Final Review still has to verify the complete session, current sources, output preimages, and target ownership. A failure at that stage keeps output blocked and shows **Needs fixes** even if earlier messages said the individual edits were valid.

For Scarlet and Violet and Legends Z-A source verification, read the reason, relative resource, and recovery guidance shown above technical details:

| Failure | What it means | Next step |
| --- | --- | --- |
| Invalid source fingerprint or review metadata | KM Editor could not bind an internally generated plan to its sources. This alone does not prove the game files are unreadable. | Stage the affected changes again and Review. If it repeats on the current release, report the code and affected resource. |
| Missing or inaccessible source or output preimage | A required current resource could not be read. | Correct access or the named source condition, then review again. |
| Unsupported or invalid data | The loaded resource does not satisfy that reader's supported format. | Check the selected game, data support, and source layer. Preserve the original files. |
| Source or output changed after Review | The saved plan no longer describes current bytes. | Reload the affected editor and create a fresh Review before Apply. |

For example, another program holding the named output file open can block a fresh preimage read. Closing that handle and reviewing again addresses a different problem from malformed internal metadata. Use the diagnostic's recovery action; do not delete output history or replace clean sources simply because both failures occurred during Review.

## Interpreting Performance Outcomes

Successful output retires informational messages about pending validation and plan previews. Repeated preview messages should not accumulate after a combined apply. Warnings, errors, and current output instructions remain visible. Applied changes can be inspected separately in [[History]].

For app-specific RAM and VRAM readings, header options, and unavailable values, see [[Settings#diagnostics-and-memory]]. A memory reading covers this app and its workers, not the whole system.

Settings groups local performance samples into **Successful**, **Expected rejection**, and **Unexpected failure**. Expected rejections include canceled, superseded, unsupported, and safely blocked requests. They are useful lifecycle evidence, not proof that output was damaged. Unexpected failures may need investigation when the requested action did not complete.

**Copy raw summary** produces a session-only, content-blind schema-2 report containing command names, rounded timing aggregates, and outcome counts. It contains no response payloads, exception details, record identities, or project contents and is never uploaded automatically.

## Quick Decision Flow

```mermaid
flowchart TB
    A["Something failed"] --> B{"Does the message name a correction?"}
    B -->|Yes| C["Correct the named path, value, or conflict"]
    C --> D["Retry the same action"]
    B -->|No| E{"Incident fingerprint shown?"}
    E -->|Yes| F["Capture the full report identifiers"]
    E -->|No| G["Open the game troubleshooting page"]
    D -->|Still fails| G
    F --> H["Create a GitHub issue"]
```

## Identifier Families

| Family | Area |
| --- | --- |
| `KM-ZA-*` | A known Legends Z-A workflow condition in the Moves, Pokemon, or Items editor. |
| `KM-SWSH-*` | A known Sword and Shield workflow condition, including Dynamax Adventures and Royal Candy. |
| `KM-BRIDGE-*` | Backend communication, contract, resource or data conditions. This family also includes classified source and memory failures, so the code alone does not mean the transport failed. |
| `KM-DESKTOP-*` | A desktop action such as an update, file picker, app restart, window, or shell operation failed. |
| `KM-UI-*` | The interface encountered a render, background action, or unhandled failure. |
| `KM-INCIDENT-*` | A deterministic fingerprint for an unexpected failure. It helps match repeated incidents without replacing the semantic code or message. |
| `KM-REQUEST-*` | A correlation ID that ties one desktop bridge request to its response. It is not a diagnosis by itself. |

For example, a known timing profile problem can report `KM-ZA-MOVES-TIMING-PROFILE-MISSING`. If the same operation also fails unexpectedly, the report can add a separate `KM-INCIDENT-BRIDGE-*` fingerprint and request IDs.

## How A Failure Becomes A Report

Known project and workflow failures keep structured context such as the game area, safe virtual path, selected source layer, and recovery action. Unexpected bridge failures are classified into a stable failure area when possible, then receive an incident fingerprint after unsafe local detail has been removed.

```mermaid
flowchart LR
    A["Workflow or bridge failure"] --> B["Classify failure area"]
    B --> C["Preserve safe project context"]
    C --> D["Create user-facing message"]
    D --> E["Attach semantic code when known"]
    D --> F["Attach incident fingerprint when unexpected"]
    D --> G["Keep request correlation"]
```

The identifiers answer different questions:

| Report part | Question it answers |
| --- | --- |
| Message and recovery guidance | What should I correct now? |
| Semantic code | Which known product condition is this? |
| Incident fingerprint | Have other unexpected failures followed the same sanitized shape? |
| Request IDs | Which interface request and backend response belong together? |
| Safe virtual path and source layer | Which project resource was being read or written without exposing the full local path? |

Two reports can share a semantic code but have different record context. Two repeated unexpected incidents can share a fingerprint while carrying different request IDs. Include the complete set instead of treating one identifier as a substitute for the rest.

## Before Reporting A Problem

Use the troubleshooting page for your selected game first:

* [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]]
* [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]]
* [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]

If the problem remains, collect:

1. The KM Editor version from Settings.
2. The selected game and editor.
3. The exact button or action that failed.
4. The complete diagnostic message.
5. The semantic code, if shown.
6. The incident fingerprint, if shown.
7. The request ID and response request ID, if shown.
8. A screenshot that includes the surrounding panel, not only the last line.
9. Whether the issue repeats after reopening the same project.
10. Whether the Output Root already contained another mod for the same file.

Do not upload copyrighted game files, personal paths, or an entire private project. If a maintainer needs a small legal diagnostic sample, they will explain exactly what is safe to provide.

## A Useful Issue Description

```text
KM Editor version:
Game:
Editor:
Action:
What I expected:
What happened:
Diagnostic message:
Semantic code:
Incident fingerprint:
Request ID:
Response request ID:
Does it repeat:
```

That is enough context to start. No autobiography required, and no one has to guess which Stage button was involved.

Report unresolved problems through [KM Editor Issues](https://github.com/KotMatrosk1n/KM-Editor/issues).

## Mod Merger Review And Recovery

Merger diagnostics distinguish source or package selection problems, unsupported formats, missing comparison data, unresolved conflicts, stale review and unsafe output. Read the reported source and field before retrying. A changed source requires a fresh scan and package confirmation; changed choices or destination contents require another review. Recovery belongs to the selected merge destination through **Output safety and recovery**, not the unrelated game project's Output Root. See [Mod Merger](Mod-Merger).
