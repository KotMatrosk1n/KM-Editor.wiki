# 3D Model Editor

Use the 3D Model Editor to reshape meshes, paint textures, adjust materials, edit motion, and compare the result with the original. It is the first entry under **Tools** for Sword, Shield, Scarlet, Violet, Legends Z-A, and Legends Arceus.

## How To Use It

1. Open your game and validate its source folders in [[Project Setup]].
2. Open **Tools > 3D Model Editor**, choose a category, and search for a model. Expand a Pokemon group to select a form or supported variant.
3. Select the model to load its preview. Choose an animation or Rest pose, then orbit, pan, or zoom to inspect it.
4. Choose **Edit Model** beside the selected name to open the editing workspace.
5. Select a part, material, or texture, make supported changes, and stage them. Review the resulting targets in [[Changes and Apply]] before writing output.

Browsing, camera movement, playback, selection, and preview display modes do not write game files. Editing does not change the clean Base RomFS.

The catalog includes Pokemon, Trainers, NPCs, Objects and props, Environment, and Other or unclassified entries when supported assets exist. A catalog entry identifies a loadable asset, not a complete assembly of every related character part or effect.

In Sword and Shield, enabled forms from [Restore Missing Pokemon](Restore-Missing-Pokemon) appear in the Pokemon model picker when their compatible assets are present. Expand the species and select the form by name. Labels use the active project text and fall back to base text.

## Keep a version before editing

Open command search with **F3**. Save a local version before a large change. Use the comparison controls to view the original, a pinned reference, or two models together in a scene. Camera bookmarks, visibility sets, and preview poses help you compare the same view. The game controls the final scale, timing, lighting, and effects.

Before staging, open **Validation**. It checks the model and tries an export in memory. Use the results to select affected vertices, inspect a material or texture, or jump to a frame. A local version preserves work for later. Stage supported edits, review them in **Changes**, and apply to write the mod.

When importing a model package, choose the matching game and model. KM Editor replays the edits against the current files and compares the result with the package contents before offering the edits for review.

## Meshes and bones

Use **Outliner** to find a mesh, material, texture, bone, or animation. Frame a selection, isolate it, or have the camera follow your next selection. In **Modeling**, press **G** to move, **R** to rotate, or **S** to scale.

Select vertices, edges, or faces with a box, circle, lasso, or edge loop. Use Knife or Loop Cut to divide a surface, inset or bevel faces, or reduce detail by grouping nearby vertices. Clay and Scrape respond to pen pressure. **Adaptive Detail** splits long edges beneath the brush and updates adjacent faces. For UVs, unwrap by angle, pin vertices before relaxing the rest, and stitch seams.

**Replace Character** fits imported geometry to the current model. It matches shapes and materials, maps compatible weights to the game skeleton, and fills missing weights from nearby vertices on the original mesh. You can bring in missing bones with their weights or add a child to an existing bone. Original bones keep their order and parents.

Stage added bones with the mesh that uses them. KM Editor checks that the pending skeleton contains the same additions, then reopens the package to verify the mesh and linked detail levels. **Sync detail levels** carries position edits to matching material regions. Check lower levels after removing faces or parts. Save a `.kmesh` project to resume work later.

## Paint and materials

Paint or project an image across UV seams, mirror strokes, or put color adjustments on a separate layer. Compare the original and changed pixels on each linked texture. Check which forms share a color map before adjusting variants. Each selected image gets one adjustment from its own original colors.

You can bake curvature, ambient occlusion, and normals from the mesh. In Materials, pin a property or filter to changed values. You can paste compatible numeric properties across selected materials in the same file and undo the group together.

## Edit an animation

1. Choose the action and check which actions share its clip. To change just one, give the action its own copy of the motion and linked files. A shared clip keeps edits linked. Replacing a trigger keeps the previous action under a name starting with `Original_`.
2. In **Dope sheet**, small ticks show original keys and diamonds show your edits. In **Curve X**, **Curve Y**, or **Curve Z**, the original curve and edit offsets use separate scales aligned by frame. Hiding the reference preserves your keys.
3. Edit source keys, root motion, frame rate, or looping as needed. Copy matching bone curves to keep the destination timing, layers, and facial material keys. Linked tracks keep their frame range.
4. Inspect ground contact for clipping, height, and sliding. Corrections go on separate layers. Scan animations and jump to flagged frames before staging. Save a `.kmanim` project to keep layers, contacts, and markers.

### Blend clips and inspect the result

In **Animation Tools**, combine clips or saved actions as strips. For example, keep a walk cycle, add a head turn, and limit the second strip to the neck branch. Repeat or reverse strips as needed. Pin a foot or aim a knee with a pole target before baking the controls and strips into editable layers. A saved animation project includes the actions used by its strips.

**Check Encoded Motion** reopens the game animation and shows joint differences frame by frame. Missing channels, duplicate channels, or changed samples can stop encoding.

### Time a game event

Select a timeline marker to jump to its frame and open the matching controls. The **Game Event Timeline** lets you move or stretch a group, align it with a preview cue, or copy supported events to a compatible clip. Each copy keeps its original event reference. If one event falls outside the destination clip, the entire edit is rejected. System triggers cannot be duplicated.

Audio waveforms, particle cues, and camera shots are preview references. To change timing in the game, move and stage the corresponding game events. Some attacks control their own effects and sounds.

## Legends Arceus

PLA discovery uses its Pokemon resource catalog, not trainer, NPC, object, or field models. Forms sharing one complete resource graph appear once, while declared shiny variants remain available. Browsing the catalog does not require compression support; preparing a selected model does.

Resources resolve by full member path in the owning archive under `bin/archive/pokemon/`. Supported materials, texture bindings, and color texture edits stage through the PLA transaction. Channel textures remain read only. Restore Vanilla follows the complete known graph, including declared animation and effect resources, while preserving unrelated output.

For example, recoloring one supported body texture updates that archive member, not every Pokemon archive. The writer appends changed member payloads and retains unchanged compressed members and opaque data. Ambiguous catalog identities, loose model overrides, and changed archive directories prevent editing.

The preview uses stored model scale. Encounter size, Alpha presentation, particles, and unsupported material animation channels are not simulated. Ordinary and special battle clips with the same name remain distinct choices.

## Workspace And Playback

Resize the timeline and panels or switch between compact and comfortable controls. **Ctrl+Space** maximizes the viewport and restores the layout when pressed again. Panel sizes and visibility are saved locally for each workspace.

Open a texture by its thumbnail. In **Changes**, you can revert one material property, a texture draft, or an independent mesh edit. Changes that depend on the same rig or import plan stay together.

| Action | Purpose |
| --- | --- |
| Orbit, pan, zoom, and Reset camera | Position the preview without changing the model |
| Standard and orthographic views | Inspect proportions and alignment |
| Parts, visibility, and isolation | Focus on selected meshes |
| Wireframe and selection outlines | Inspect geometry; selection uses amber and wireframe uses blue |
| Play, pause, restart, loop, and seek | Inspect supported animation tracks |
| Frame steps and playback range | Examine an exact point or section of a clip |
| Original and Edited | Compare original game assets with the current edit preview |
| Undo and redo | Move through the current model draft history |

Animation support includes verified skeletal, visibility, color, and texture coordinate tracks. Some clips contain only material animation. Shorter supported curves retain their final value for the rest of the clip. Shared clips use tracks belonging to the selected model rather than assembling every companion object.

## Category Actions And Closing

Materials contains material properties, tints and texture bindings. Textures contains texture recoloring and inspection. Stage and Discard controls stay in the top area for the active category, and switching categories preserves drafts. Selecting a material outlines its visible meshes.

Close editor remains available while drafts, staged changes or operations exist. The confirmation lets you stay or close and discard unstaged drafts. Staged edits remain in Changes, and already submitted operations can finish after closing.

## Texture And Material Ownership

Each game family uses its own readers, source resolution, and writers. A model can depend on several geometry, material, texture, and animation resources. A visible model is therefore not necessarily one replaceable file.

```mermaid
flowchart LR
    A["Base assets and supported output overrides"] --> B["Selected model and dependencies"]
    B --> C["Material or texture draft"]
    C --> D["Preview and compare"]
    D --> E["Stage supported edits"]
    E --> F["Review owned output targets"]
    F --> G["Write selected game format"]
```

Texture recoloring preserves the source container, channel format, dimensions, mip levels, and supported alpha behavior. BC4 and BC5 data textures remain read only for recoloring. They carry data channels and must not be treated as ordinary RGB artwork.

Material controls expose only supported values, bindings, and sampler fields. Writers preserve unrelated fields and resources. A texture shared by several model parts can affect all parts that use it; inspect the linked parts before applying a recolor.

For example, changing one supported body color stages the recolor for that texture resource. Rotating the model, hiding its eyes in the preview, or enabling wireframe adds no output edit. The review lists the actual written resources, which can also be used by other parts of the model.

## Original Values And Restoration

An individual field reset returns to the value loaded for that editing session. **Restore Vanilla** restores supported assets from the original game source for the selected model and stages them through the normal output review.

Those operations differ when the Output Root already contains a mod. A field reset can return to that loaded mod value, while vanilla restoration uses the clean base assets. Restoration follows the known dependency graph and preserves independent output owners.

Original and Edited comparison keeps the current camera and pauses playback. It does not write either preview to disk. Staging creates a boundary in the model draft history; output transactions are recorded separately in [[History]].

## Recolor Tolerance

At 0 percent, tolerance matches only the source color. At 100 percent, it affects every visible color in the selected texture. Start with a narrow tolerance when changing one color. Materials can also tint a texture, so the visible model color need not equal one pixel in the source image.

An eye can use separate eyelid and iris textures. Select the resource containing the intended region before recoloring; selecting red in an eyelid texture does not select every red iris on the model.

## Texture Inspection And PNG Export

The texture inspector loads the selected full size source image and applies the current supported recolor rules. It provides RGBA channel views, a transparency checkerboard, zoom, pan, and UV overlays.

PNG export writes the full resolution edited RGBA image. Channel isolation, UV lines, the checkerboard, and the 3D preview resolution setting are excluded from the exported image. UV lines show mesh coordinates, which may differ from the final coordinates used by a specialized game shader. To import a still PNG, choose an editable color texture and match its original dimensions. The limit is 24 MiB. A texture can have up to 32 layers, including one imported image. Importing again replaces that layer in place. Imported images can supply transparency. KM Editor rebuilds the smaller texture levels.

## Lighting, Resolution, And Caches

The native viewport uses DX12 with automatic adapter selection. **Studio** provides a movable light independent of the camera. **In Game** approximates neutral outdoor lighting; it does not reproduce extracted scene lights, shadows, weather, or time of day. Saved backgrounds offer a solid color or Studio grid.

**Settings > Data Cache > 3D Model Resolution** offers Quarter, Half, and Full resolution. These reduce texture width and height in the preview, not geometry, saved texture dimensions, or PNG export dimensions. A 1024 by 1024 texture previews at 256 by 256 in Quarter mode and still exports at 1024 by 1024.

Bounded caches reuse unchanged model dependencies and decoded resources. Source hashes are checked when reusing a model, so a changed file is not accepted merely because its size or timestamp stayed the same. Closing a preview releases its active graphics resources.

## Custom Replacements And Effects

Supported custom replacements must already use the selected game's model formats. Preview and editing resolve the current geometry, materials, textures and animations together, including changed resource names and dependencies. Original comparison and Restore Vanilla resolve the clean base dependency graph separately; the custom graph is not assumed to have the original topology.

For example, a replacement with a different body material and extra texture can be recolored through its current resources. Original comparison shows the base model and base dependencies, while restoring a supported original resource does not overwrite an unrelated texture merely because it shares the archive. Missing original members can be restored from the clean source through the supported output writer. Preview success alone does not establish that an arbitrary replacement works in game.

The preview accepts supported BGRA textures and bounded stored mip tails. Incomplete triangles can be omitted from the preview without rewriting geometry, repeated node labels retain valid bindings, and texture edits preserve dimensions, formats, mip layout and unrelated content. Invalid resource ranges remain errors.

Supported fire materials use their source colors, textures, UV animation and linked coverage masks. An enabled emission map retains its authored intensity, including zero. A mask mesh contributes effect coverage rather than appearing as an opaque white shell. Lighting, fire shading, and specialized surface effects may look different in game.

## Limits And Recovery

Effects, morph targets, arbitrary assemblies of character parts, and some specialized materials remain unsupported or approximate. Picking tests visible triangles rather than transparent texels, so a transparent portion of a textured mesh may still be selected.

Missing optional animations may leave supported geometry viewable with a warning. An unsupported model format or unavailable DX12 adapter can prevent the preview from loading. Check the selected game and source folders, then use **Reload catalog** after correcting them. See [[Error Codes And Diagnostics]] for reporting an unsupported asset.

## Restored Sword And Shield Pokemon

Enabled [restored Pokemon](Restore-Missing-Pokemon) appear in the effective model catalog. Preview and supported texture and material edits use the restored assets. Reset uses the prepared restoration default rather than a nonexistent complete native model for that slot.

Successive model revisions remain associated with the restored species. Disabling retains compatible customizations; Remove Assets stages retirement of the species' owned model edits and resources. References must be cleared, unrelated assets remain preserved, and packages required by checkpoints or recovery are retained.

Related: [[Sound Studio]], [[Settings]], [[Project Setup]], and [[Changes and Apply]].
