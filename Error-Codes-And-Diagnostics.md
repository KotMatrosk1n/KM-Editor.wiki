# Error Codes And Diagnostics

KM Editor reports expected problems as **diagnostics** and unexpected failures as **error codes**. Start with the diagnostic text. It usually tells you exactly which path, record, field, or output file needs attention.

## Diagnostic Or Error Code?

| What you see | What it means | First move |
| --- | --- | --- |
| Info diagnostic | Context about a valid plan or completed action. | Read it, then continue. |
| Warning diagnostic | The action may work, but there is a conflict or unusual condition to review. | Confirm the source and output plan. |
| Error diagnostic | KM Editor understands the problem and blocked the action. | Correct the named path, value, or conflict. |
| `KM-...` error code | An unexpected UI, bridge, or desktop failure occurred. | Capture the full message and report it. |

## Where To Look

Diagnostics appear beside the workflow that owns the action:

* [[Project Setup]] shows path and project health problems.
* [[Changes and Apply]] shows normal session, plan, and output problems.
* Self-contained advanced editors show their own staging and apply diagnostics.
* Import, export, merger, cache, and patch tools report inside their own page.

Record IDs, field keys, archive paths, and output paths stay visible because they are often the useful part of a report. A local path can reveal your account or folder names, so redact that prefix before posting publicly.

## Quick Decision Flow

```mermaid
flowchart TB
    A["Something failed"] --> B{"Plain diagnostic?"}
    B -->|Yes| C["Follow the named path, field, or conflict"]
    C --> D["Retry the same action"]
    B -->|No| E{"KM error code shown?"}
    E -->|Yes| F["Capture code, full message, version, and action"]
    E -->|No| G["Open the game troubleshooting page"]
    D -->|Still fails| G
    F --> H["Create a GitHub issue"]
```

## Error Code Families

Codes use a short family name and a stable six-character signature, for example:

```text
KM-UI-RENDER-ABC123
```

| Family | Area |
| --- | --- |
| `KM-BRIDGE-*` | Communication between the desktop interface and the editing backend failed before a normal diagnostic returned. |
| `KM-DESKTOP-*` | A desktop action such as an updater, file picker, window, or shell operation failed. |
| `KM-UI-RENDER-*` | A screen failed while rendering. |
| `KM-UI-UNHANDLED-*` | An unexpected interface error escaped its normal workflow. |
| `KM-UI-PROMISE-*` | A background interface action failed without its normal handler. |

The signature helps group repeated failures. It is not a substitute for the full message because different project details can reach the same failure area.

## Before Reporting A Problem

Use the troubleshooting page for your selected game first:

* [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]]
* [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]]
* [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]

If the problem remains, collect:

1. The KM Editor version from Settings.
2. The selected game and editor.
3. The exact button or action that failed.
4. The complete diagnostic or error code.
5. A screenshot that includes the surrounding panel, not only the last line.
6. Whether the issue repeats after reopening the same project.
7. Whether the Output Root already contained another mod for the same file.

Do not upload copyrighted game files, personal paths, or an entire private project. If a maintainer needs a small legal diagnostic sample, they will explain exactly what is safe to provide.

## A Useful Issue Description

```text
KM Editor version:
Game:
Editor:
Action:
What I expected:
What happened:
Diagnostic or error code:
Does it repeat:
```

That is enough context to start. No autobiography required, and no one has to guess which Stage button was involved.

Report unresolved problems through [KM Editor Issues](https://github.com/KotMatrosk1n/KM-Editor/issues).
