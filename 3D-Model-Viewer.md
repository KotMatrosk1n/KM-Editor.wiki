# 3D Model Viewer

The Scarlet and Violet 3D Model Viewer previews supported models and animations inside KM Editor. It is read only: selecting a model, moving the camera, or playing an animation does not stage an edit, export a model, or write game output.

## How To Use It

1. Open a Scarlet or Violet project and validate its base and support folders in [[Project Setup]].
2. Enable **Show Beta Editors** in **Settings > Beta Editors**.
3. Open **Beta Editors > 3D Model Viewer**.
4. Choose a category and search by name, number, or model identifier. Expand a Pokemon group to choose its form or variant.
5. Select a model to load the embedded preview. Choose a supported animation or **Rest pose** when available.

The catalog includes Pokemon, Trainers, NPCs, Objects and props, Environment, and Other or unclassified entries when verified assets exist in the project. An entry identifies a loadable asset, not a guarantee that every related character part or effect can be assembled.

## Camera And Playback

| Action | Control |
| --- | --- |
| Orbit | Drag in the viewport or use the arrow keys while it has focus |
| Pan | Right-drag |
| Zoom | Mouse wheel |
| Reset camera | Reset camera button or R |
| Fit the model in view | Frame model button or F |
| Return keyboard focus to the page | Tab or Escape |

Playback supports play, pause, restart, looping, play once, seeking, and speeds from 0.25x to 4x. Select Rest pose to inspect the geometry without an active clip. Camera movement and playback are preview state and do not alter the source asset.

## Rendering And Supported Data

The native desktop viewer uses DX12 and selects a graphics adapter automatically. The adapter is shown beneath the viewport. There is no CPU/GPU workload selector or alternate graphics-backend setting.

Supported data includes static geometry, base textures and layered colors, skeletal animation, and supported visibility, color, and texture-coordinate tracks. Small compressed textures retain their logical dimensions, and material textures follow their declared sampler slots.

For example, a clip may hide a mesh that is visible in the rest pose. Switching clips resets the supported clip state instead of carrying the previous clip's visibility into the next animation.

Lighting and curve interpolation are approximate. Effects, morph targets, some material channels, and complete shared character assembly are not supported. A preview is not a claim of exact in-game appearance.

## If A Preview Cannot Load

Use **Reload catalog** after correcting the selected project's source or support folders. Confirm that the required files are readable and try another model. Missing optional animation data can leave the geometry viewable with a warning; an unsupported geometry format can prevent that model from loading.

An unavailable DX12 adapter prevents the native preview from opening. Browser-only sessions do not provide the native viewer. Read the model diagnostic for the affected operation; [[Error Codes And Diagnostics]] explains common reporting controls.

Related: [[Scarlet And Violet Overview|Scarlet-and-Violet-Overview]], [[Settings]], and [[Project Setup]].
