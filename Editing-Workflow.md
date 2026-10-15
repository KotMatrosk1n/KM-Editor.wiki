# Editing Workflow

KM Editor separates typing a value from writing a mod. Most editors stage changes in a temporary session first, giving you a chance to validate the complete set and inspect every target file.

## The Three States

| State | Where it exists | Written to output? |
| --- | --- | --- |
| Local draft | The current editor and, for supported ordinary editors, private project draft storage | No |
| Pending change | The shared edit session | No |
| Applied output | The selected Output Root | Yes |

A local draft is what you are changing right now. Staging the record turns its meaningful differences into pending changes. Applying from [[Changes and Apply]] writes the reviewed result.

## Editor Session Bar

Ordinary record editors begin in **Viewing** mode. Their shared session bar sits directly below the search and metrics toolbar and remains visible while the page scrolls. Choose **Start Editing** to enter **Editing** mode for that editor.

Search, filters, record selection, compatibility browsing, timing selectors, and other inspection controls remain available while Viewing because they do not change data. Field inputs, restoration, repair, bulk actions, structural controls, and other mutations require Editing. When a record cannot be edited safely, the bar shows **Read only** and explains the blocked state where available.

The bar keeps the current session state and Start Editing action easy to reach. Pokemon also keeps Stage, Cancel, and its draft summary in the active bar, while other editors retain their existing record actions. The layout adapts when the workspace narrows. Dedicated advanced workflows retain their own configure, stage, review, and apply controls when they need separate file ownership.

## Normal Editor Flow

```mermaid
flowchart LR
    A["Select a record"] --> B["Start Editing"]
    B --> C["Edit and Stage"]
    C --> D["Pending session"]
    D --> E["Review staged changes"]
    E --> F["Review files and diagnostics"]
    F --> G["Choose output mode"]
    G --> H["Output Root"]
```

1. Open a validated project, open **Workflows**, and choose or search for an editor.
2. Select a record and choose **Start Editing**.
3. Change one or more fields.
4. Press **Stage**. This adds the changes to the pending session but does not write game files.
5. Repeat for other records or editors if they belong in the same output pass.
6. Open [[Changes and Apply]].
7. Choose **Review**, read the plan and diagnostics, and apply the output.

Only actual differences should enter the session. Opening a record and staging it unchanged is not a useful mod, no matter how committed you felt while clicking.

The Workflows page lists supported editor workflows for the selected game and keeps matching entries visible while you search. Its pending-work shortcut opens Changes when staged edits are waiting for review. Standalone tools remain available from the sidebar. [[Gameplay Settings]] keeps its exact-build review and single-use apply flow inside the Beta editor because it writes one coordinated target-specific ExeFS, RomFS, settings journal, and ownership manifest rather than ordinary pending records.

### Worked Example: One Session, Two Editors

Imagine changing a Pokemon's base HP and the price of an item:

1. Start editing the Pokemon, change HP, and stage that record.
2. Open the Items editor, change the price, and stage the item.
3. Changes now holds two logical edits grouped under their owning editors.
4. Review resolves both edits against the same project revision and lists every physical target file.
5. Apply writes the combined reviewed plan.

The session does not copy an entire editor screen. It records meaningful field operations with record identity and source context. That is why removing the price row leaves the Pokemon edit intact, and why changing the project paths invalidates the session instead of silently retargeting it.

## Protected Drafts And Record Tabs

Items, Moves, Pokemon, Trainers, and Text use durable per-record drafts. A draft is stored in KM Editor's private project workspace with its exact game, record identity, adapter version, and source revision. It can be restored after navigation or a later launch when the source is still the one that was edited.

If the source changed, KM Editor does not silently attach the saved values to the new row. It asks you to discard the draft or explicitly reconcile it. A storage failure keeps the in-window values protected and cancels navigation that could lose them. Record tabs carrying a protected draft cannot be closed until the draft is safely stored, staged, or discarded.

These drafts are not pending changes and are not part of game output. Staging still creates the reviewed edit-session operations described above.

## Row Copy And Paste

Right-click a supported row, or press **Shift+F10**, to open its copy and paste actions. Row clipboard support covers Pokemon learnset rows, encounter slots, and trainer party members for the supported Sword and Shield, Scarlet and Violet, and Legends Z-A profiles.

With a supported row focused, **Ctrl+C** and **Ctrl+V** use the same internal row clipboard. Inside a text input, those shortcuts keep their normal text-editing behavior. External clipboard text cannot be pasted as a game record.

The clipboard stores named fields under a versioned row schema instead of treating the row as unstructured text. Paste requires the same active project, game profile, compatible editor row type, and current destination revision. Unsupported fields are not invented, and a destination editor still applies its own field, species, move, value, and slot validation.

Learnset rows can use supported replace or append behavior. Encounter and trainer rows replace one compatible destination row or slot. A copied trainer party member can be reused across compatible destinations. Pasted members remain local drafts until **Stage Trainer Changes** submits the retained trainer and party edits together.

Trainer drafting can span several trainers and party slots before staging. Fill new slots consecutively: a valid draft in the preceding slot counts, but an empty or invalid gap still blocks the next slot. One Stage action submits the ordered batch; a failure keeps the drafts available for correction. A successful Stage clears only the submitted values, preserving newer input.

## Leaving An Editor

KM Editor warns before leaving when the current editor has a dirty draft, or when the destination cannot safely share or own the pending session. Compatible normal editors can participate in the same shared session, so moving between them does not require discarding pending work.

Opening **Changes** from an editor with staged work and no local draft does not require a revert. If unstaged input remains, the warning distinguishes that draft from the already staged session. Discarding the named local draft leaves the staged session ready for Review. Drafts retained under another record, filter, page, or party slot still count; hiding a row is not a way to discard its input.

When a warning offers **Switch and Revert**, that action discards the local draft or pending session named by the warning but keeps the validated project open. Use it only when you intend to abandon that work. You can then open the destination without validating paths again.

Changing the selected game, base paths, or Output Root is different. Those actions can change the effective source files. Select **Validate Paths** afterward; validation clears project-scoped data and reloads the selected project.

## Pending Changes

Changes groups pending rows by editor. Each row identifies the record, field, new value, record key, field key, and source where available. You can reopen the owning editor or remove one row without discarding the rest of the session.

Related fields may be staged as one logical record update. This lets KM Editor validate and write them together instead of leaving a record half changed.

Each editor validates and updates the changes it owns while keeping other editors' pending work in the shared session. If a batch fails, it does not publish a partially staged result. For example, a Pokemon compatibility edit and a Trainer team edit can remain together through Stage, Review, and Apply without either editor interpreting the other's field keys.

## Encounter Batches And Shared Dependencies

Wild Encounter drafting can span records and slots. **Stage Encounter Changes** submits the retained drafts together, including records outside the current selection. Shared fields are staged once, and invalid drafts prevent a partial batch.

Combined editor output resolves dependencies before dependent records are written. For example, a Pokemon table change and a trainer party edit can apply together even when the first creates a new output copy of a shared lookup table. A move change is resolved before a dependent Rental Pokemon or Starmobile assignment. This does not bypass final record validity or source checks.

### Why A Review Can Become Stale

A reviewed plan belongs to one exact pending set and one exact project state. Editing another value, changing an output mode, refreshing a source, or selecting a different Output Root can change the files or byte ranges the plan would own. KM Editor therefore requires another review rather than applying an old answer to new inputs.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending: Stage
    Pending --> Reviewed: Review
    Reviewed --> Pending: Session or source changes
    Reviewed --> Applied: Apply exact plan
    Applied --> [*]
```

## Workbench And Read-Only Analysis

[[Workbench]] navigation, [[Semantic Explore]], [[Balance Lab]], [[Game Tools]], and [[Research Lab]] do not create pending edits. They can open an exact supported record in its owning editor, but drafting and staging still begin only inside that editor.

[[Guided Design]] and [[Semantic Merge And Recipes]] can produce bounded proposals or disabled imports. They do not write output directly. Named Change Set management is currently hidden, so a disabled imported set is not a complete apply route.

## Mod Merger

[Mod Merger](Mod-Merger) has its own source list, package selection, comparison review and export destination. Basic can be used before project validation; Advanced adds matching original files. It does not stage imported archives into the normal editor session. Unresolved conflicts or changed inputs require another review before export.

## Advanced Editor Flow

Some advanced editors keep staging, diagnostics, review, and output inside their own page.

```mermaid
flowchart LR
    A["Stage advanced patch"] --> B["Review local plan"]
    B --> C["Apply from that editor"]
    C --> D["Owned output files"]
```

This is used when an executable patch or tightly owned workflow should not mix with the shared session. Read that editor's page before applying it. If it owns `exefs/main`, combining it with another executable mod requires special care.

## Imports And Exports

[[Dump Importer]] currently supports item-price files. A valid preview replaces only the pending price batch owned by the previous Dump Importer preview, then stages accepted rows into the shared session. Rejected rows are atomic and stage none of their fields. Unrelated editor-owned pending changes remain. A file or header failure before a valid table leaves the previous session unchanged. Imported edits still go through validation and output review.

[[Game Dump]] is an export tool. It builds every selected category in staging, promotes the manifest last, and attempts to restore every touched target if the run fails. It writes readable files to its separate destination and does not create pending changes.

## Recovery Rules

* Remove a bad pending row if the rest of the session is correct.
* Use **Cancel** on Changes when the whole session should be discarded.
* Use **Switch and Revert** when you want to leave the current editor and throw away its current work.
* Revalidate paths after changing any project path.
* If output was already written, correct the edit and apply again. For a clean baseline, select a fresh empty Output Root and keep the suspect root unchanged as a backup. Never repair or replace the clean base with generated output.

The extra review step is not ceremony. It is the difference between seeing a questionable value in a list and discovering it during a three-hour playtest.

Game-specific workflow details: [[Sword and Shield Overview|Sword-and-Shield-Overview]] · [[Scarlet and Violet Overview|Scarlet-and-Violet-Overview]] · [[Legends Z-A Overview|Legends-Z-A-Overview]]

Game-specific recovery: [[Sword and Shield Troubleshooting|Sword-and-Shield-Troubleshooting]] · [[Scarlet and Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] · [[Legends Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]

## Progress Feedback

Long operations show the current activity, elapsed time, and workflow stages. Counts appear when the operation can measure them; unknown work stays indeterminate instead of showing a fabricated percentage. Completed, failed, canceled, paused, and waiting states remain distinct. A cancellation action appears only when that operation supports it.

Preparing restored Pokemon assets requires **Start Editing**. Once preparation succeeds, stage the selection and use the normal Review and Apply workflow. Preparation is not itself an output commit. See [Restore Missing Pokemon](Restore-Missing-Pokemon).
