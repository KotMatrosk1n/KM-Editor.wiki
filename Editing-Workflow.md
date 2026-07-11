# Editing Workflow

KM Editor uses edit sessions instead of writing records the instant a field changes. That is on purpose. Instant writes are exciting in the same way a trapdoor is exciting.

## Basic Flow

```mermaid
flowchart LR
    A["Editor field changes"] --> B["Save Changes"]
    B --> C["Pending edit session"]
    C --> D["Changes page"]
    D --> E["Validate"]
    E --> F["Review change plan"]
    F --> G["Apply"]
    G --> H["LayeredFS output"]
```

This is the normal editor flow used by the shared Changes page.

1. Open a validated project.
2. Open an editor.
3. Press Edit.
4. Change one or more fields.
5. Save the editor's local changes into the active edit session.
6. Open [[Changes and Apply]].
7. Validate the session.
8. Create a change plan.
9. Apply the plan to the output root.

[[Dump Importer]] joins this same flow after Preview Import. Accepted rows become pending edits, rejected rows stay out of the session, and the final write still goes through Changes.

[[Game Dump]] is different. It exports readable files to a destination folder and does not stage edits or write LayeredFS output.

## Advanced Editor Local Flow

Some Advanced Editors keep staging, validation, review, apply, and diagnostics inside their own page. That is used when a patch owns one tight workflow and should not mix its pending edits with the shared Changes queue.

```mermaid
flowchart LR
    A["Advanced Editor action"] --> B["Stage inside editor"]
    B --> C["Review inside editor"]
    C --> D["Apply inside editor"]
    D --> E["LayeredFS output"]
```

[[Hyperspace Bypass]] uses this model for Scarlet and Violet. Leaving that editor with pending Hyperspace edits prompts you to apply them in the editor or discard them first.

## Pending Changes

Saved editor edits appear as pending changes. Each pending change includes the editor, target record, field, value, and source context where available. Individual changes can be removed without canceling the whole session.

## Moving Between Editors

When an edit session or unsaved local draft is active, KM Editor prompts before leaving an editor. This prevents accidental loss of local edits that have not been saved into the session.

After you confirm Switch or Revert, KM Editor clears the current pending work and loaded editor data but keeps the validated project open. The sidebar and workflow navigation remain available, and the same project does not need another path validation. Changing the game, changing project paths, or validating a different Output Root still performs a full project reset because the project identity can change.

| State | Where it lives | Can be reviewed in Changes |
| --- | --- | --- |
| Unsaved local draft | Current editor only | No |
| Saved pending edit | Active edit session | Yes |
| Dump Importer accepted row | Active edit session | Yes |
| Advanced Editor staged edit | Owning editor panel | No |
| Reviewed change plan | Changes page | Yes |
| Applied output | LayeredFS output root | Already written |

## Validation

Validation checks whether the pending changes make sense for the loaded project and selected workflow. Examples include range checks, editable field checks, probability or level consistency checks, and rules for that editor.

## Applying

Applying writes the reviewed change plan into the output root. The base RomFS and ExeFS are not edited directly.

For Scarlet and Violet and Legends Z-A normal editors, Changes can apply standalone LayeredFS output, Trinity Mod Manager output, or Trinity Bypass output. ExeFS editors such as [[Hyperspace Bypass]] write standalone output from their own page.

## Why This Is Worth It

The session flow makes KM Editor slower to mess up and faster to recover from. You can edit a trainer, a shop, and a wild table, then review the whole set together before writing output. If one change looks wrong, remove that one change. No dramatic full session bonfire required.
