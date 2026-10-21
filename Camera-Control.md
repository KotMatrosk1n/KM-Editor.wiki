# Camera Control

Camera Control adds an **Unlocked Camera** choice to Sword and Shield's Options menu. On supported outdoor maps, the right stick rotates the camera while normal event and scene cameras retain control when needed. This is a Beta editor for the supported 1.3.2 builds.

## How To Use It

1. Validate the project and enable Beta Editors in Settings.
2. Set up [Camera Hook](Camera-Hook) for the selected emulator if the settings support is not installed.
3. Open **Camera Control**, review the preparation, and apply it to the project's Output Root.
4. Copy the generated game output to your mod installation, then enable **Unlocked Camera** in the game's Options menu.

Game output and the emulator settings support are separate deliveries. KM Editor does not copy or link your project Output Root into an emulator. A supported console delivery carries its settings alongside the generated package; follow the offered target inventory.

## Where It Applies

The added control is limited to twenty verified outdoor town, route, forest, and Wild Area maps. Buildings, unknown areas, and enclosed maps do not receive the override. Native free cameras remain intact. Entering an excluded area preserves the saved preference but uses normal camera behavior; a supported outdoor initialization can resume it.

While the added camera is active, scenery and NPC visibility distances are extended to keep the rotated view useful. Native hiding rules, fades, level of detail, frustum culling, and area cleanup still apply. Event cameras and foreground tasks take priority, and the normal return transition completes before added control resumes. Full gameplay acceptance remains limited, particularly across every scene and controller setup.

Supported copied installations can offer **Review registration** before editing or removal. Registration preserves their existing feature selection; it does not enable Camera Control just because this editor initiated the review. See [Copied Native Installations](Gameplay-Settings#copied-native-installations).

## Shared Output And Removal

Camera Control, [Gameplay Settings](Gameplay-Settings), and [Battle Items](Battle-Items) compose one shared native runtime while keeping their feature selections independent. Their output includes registered executable changes, the runtime module, and matching Options text. A shared feature record and verified inverse data distinguish each feature's changes from other edits.

For example, removing Camera Control from a project that also has Gameplay Settings retains the experience controls. Removing the separate emulator support is a [Camera Hook](Camera-Hook) operation. Neither action authorizes deletion of foreign or externally changed files.

Existing compatible output is the source for a new review. After standalone editor changes, refresh and upgrade a separately installed package to include them. Damaged ownership or unknown native changes require repair or a new compatible source, rather than force removal.

Related: [Game Options](Game-Options), [Hook Architecture](Hook-Architecture), and [Output Safety And Recovery](Output-Safety-And-Recovery).
