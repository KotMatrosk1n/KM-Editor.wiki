# Changes And Apply

Changes is the "hold on, what did I just do?" page. Most saved editor edits land here before they get written to output.

## What It Shows

* The current edit session.
* Pending change count.
* Each pending change with editor, target, field, value, and source context.
* Validation diagnostics.
* The change plan after review.
* Apply results after writing output files.

Some Advanced Editors are intentionally self contained. They show staging, diagnostics, review, output plan, and apply results inside the editor instead of sending diagnostics or staged edits here. [[Type Chart|Scarlet-and-Violet-Type-Chart]] and [[Hyperspace Bypass]] use this flow for Scarlet and Violet.

[[Dump Importer]] stages accepted import rows here after Preview Import. [[Game Dump]] does not use Changes because it only exports files to the selected destination folder.

## Removing Individual Changes

Each pending change can be removed on its own. This is useful when one edit is wrong but the rest of the session should remain intact.

## Canceling A Session

Cancel discards the active edit session. Use this when the whole staged set should be abandoned.

## Validate, Review, Apply

```mermaid
flowchart TB
    A["Pending edits"] --> B["Validate session"]
    B -->|Problems found| C["Diagnostics"]
    C --> A
    B -->|Looks good| D["Review change plan"]
    D --> E["Concrete files and writes"]
    E --> F["Apply"]
    F --> G["LayeredFS output files"]
```

Validation checks the current session. Review creates the concrete file plan. Apply writes the reviewed plan to the output root.

The page is intentionally separate from normal editors so users can make several related edits, review them together, and apply them as one output pass.

## Output Modes

Sword and Shield output is standalone LayeredFS output.

For normal Scarlet and Violet editors, Changes can build either output mode:

| Button | Result |
| --- | --- |
| Output as Standalone | Writes loose LayeredFS files and patches the Scarlet and Violet Trinity descriptor when loose output overrides archive content. |
| Output for Trinity Mod Manager | Writes RomFS relative files intended for Trinity Mod Manager packaging. |

ExeFS output is standalone. If an editor patches `exefs/main`, use that editor's standalone flow instead of Trinity Mod Manager output.

## Best Habit

Read the pending list before applying. It is cheaper than opening the game, finding out a table is wrong, and then pretending that was a deliberate test.
