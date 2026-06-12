# Changes And Apply

Changes is the "hold on, what did I just do?" page. Every saved editor edit lands here before it gets written to output.

## What It Shows

- The current edit session.
- Pending change count.
- Each pending change with editor, target, field, value, and source context.
- Validation diagnostics.
- The change plan after review.
- Apply results after writing output files.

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

The page is intentionally separate from individual editors so users can make several related edits, review them together, and apply them as one output pass.

## Best Habit

Read the pending list before applying. It is cheaper than opening the game, finding out a table is wrong, and then pretending that was a deliberate test.
