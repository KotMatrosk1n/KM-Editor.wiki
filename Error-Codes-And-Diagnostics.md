# Error Codes And Diagnostics

KM Editor uses diagnostics for normal validation problems and reportable error codes for unexpected failures.

Diagnostics are the messages shown inside the app when KM Editor can explain what went wrong, such as a missing file, an invalid edit, or a merge conflict. Error codes are for the rougher cases where the app hit something unexpected and needs a screenshot or issue report.

## Where Diagnostics Appear

Diagnostics appear near the workflow that owns the action:

* Project path diagnostics appear in [[Project Setup]].
* Normal editor validation, review, and apply diagnostics appear in [[Changes and Apply]].
* Self contained Advanced Editors show their staging, review, apply, and output diagnostics inside the editor panel. [[Hyperspace Bypass]] uses this model.
* Tool diagnostics appear in the tool page that produced them when the tool owns its own output flow.

KM Editor localizes diagnostics chrome such as panel labels, severity labels, and common frontend messages. Raw backend values, file paths, and record details stay visible so reports keep the useful technical context.

## What To Do With An Error Code

If a popup or error screen shows an error code:

1. Take a screenshot that includes the whole message and the error code.
2. Open a GitHub Issue from the link shown in the message, or use the repository Issues page.
3. Include what you were doing right before the error appeared.
4. Include the KM Editor version.
5. Attach the screenshot.

Avoid posting private file paths or personal details unless they are needed to explain the problem.

## Code Format

Reportable codes look like this:

```text
KM-UI-RENDER-ABC123
```

The first part identifies the failing area. The last six characters are a short signature generated from the error details. Two users can see the same code when KM Editor hits the same failure path, but the code is not meant to replace a screenshot or a short description of what happened.

## Code Families

| Code family | Meaning | Where it usually appears |
| --- | --- | --- |
| `KM-BRIDGE-*` | The desktop UI asked the backend bridge to do work, but the request failed before the backend returned a normal diagnostic. | Diagnostics panel, usually after clicking a validate, stage, review, or apply button. |
| `KM-DESKTOP-*` | A native desktop service failed in a reportable path, such as a shell, updater, file picker, or app window action. | Popup or diagnostics panel if a desktop service failure is routed through the reportable error handler. |
| `KM-UI-RENDER-*` | The React interface crashed while rendering part of the screen. | Full screen critical error panel. |
| `KM-UI-UNHANDLED-*` | The app hit an unexpected browser/UI error outside a normal editor workflow. | Popup shown by the global error handler. |
| `KM-UI-PROMISE-*` | A background async action failed without being caught by its normal workflow handler. | Popup shown by the global promise rejection handler. |

## Diagnostics Without Codes

Most warnings and errors do not need a code. If KM Editor can tell what is wrong, it will show a plain diagnostic instead. Examples include:

- A selected path does not exist.
- A project path is for the wrong game.
- A pending edit is invalid.
- A Mod Merger file needs conflict resolution.
- A workflow cannot find a required RomFS or ExeFS file.

These messages are usually actionable on their own. You can still report them if they seem wrong, but a code is mainly for unexpected failures.

## When Reporting

Good issue reports include:

- The exact error code.
- The screen or editor you were using.
- The action you clicked.
- Whether the problem happens every time.
- Any diagnostics shown above or below the code.

That small bit of context saves a lot of guessing.
