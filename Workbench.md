# Workbench

Workbench is the project hub for navigation and personal organization. Open it after validating a project to use recents, pins, bookmarks, saved views, notes, and output profiles. [Record Search And Inspector](Record-Search-And-Inspector) provides supported record lookup and context.

## Start Here

1. Validate the intended project in [[Project Setup]].
2. Open **Workbench** from the sidebar.
3. Use recents, pins, bookmarks, saved views, or the command palette to reach a known target.
4. Inspect the selected record and use its owning editor to make changes.

Analysis Tools and their background preparation were removed in 2.6.8. Existing projects do not require migration. Game data caches, supported record search, and Inspector remain separate features.

## Navigation And Personal Tools

| Tool | Purpose |
| --- | --- |
| Back and Forward | Move through committed workspace locations while pruning targets that are no longer available. |
| Command palette | Search available commands and supported semantic entities without duplicating ordinary sidebar navigation. |
| Record tabs | Keep up to 12 eligible records in most-recent-first order, use human record names, and protect tabs that still own an unsafe draft. |
| Inspector | Show the selected record's human name, localized game and editor scope, and a verified record summary when available. |
| Recents, pins, and bookmarks | Reopen project-scoped targets through the same guarded navigation used by editors. |
| Saved views | Store a supported Workbench view and its bounded configuration. |
| Notes | Attach private text to an exact stable target. |
| Output profiles | Remember project output choices and activate them through reviewed project relocation. |
| Capability discovery | Show whether a project feature is available, blocked, partial, or unavailable. |

Selecting or activating an eligible record moves its tab to the left without duplication. A Pokemon evolution view or Trainer party view reuses its parent record tab. Typing in a record search does not select intermediate results, create or promote tabs, clear the search, remount the editor, or scroll the page. Promoting a tab scrolls only the tab rail.

Record tabs are available only when KM Editor can verify a stable identity and protect the editor draft. Other locations continue to use Back, Forward, recents, pins, and bookmarks. Stable record IDs remain navigation identities and are not used as the visible Inspector target title.

Recent records form an ordered list with the active destination identified. Enabled interactive editor rows can be activated with Enter or Space, and searchable finite selectors expose their choices inside KM Editor. Disabled choices remain unavailable; keyboard navigation does not bypass a draft or field restriction.

## Record Lookup And Editing

Open record search through the command palette or inspect an eligible record in its editor. Provider coverage determines which fields and relationships are available. Selecting a result uses the same guarded navigation as other editor locations and does not stage an edit.

For example, finding a Pokemon record can open that record in Pokemon. Its Inspector can describe supported references and provenance, while changes still begin in the Pokemon editor and follow Stage, Review, and Apply. Use [Mod Merger](Mod-Merger) for supported mod combination and [Randomizer](Randomizer) for its supported generated edits.

## Identity, Freshness, And Privacy

Every supported target is bound to the selected game, project, build, source layer, and current project revision. A late result from an older project or query is discarded instead of replacing the newer view. Human-readable names are display data; stable record identities decide navigation and comparison.

Personal tools are stored in bounded private application or project documents. Notes, saved views, shortcuts, output profiles, and research annotations are not written into the mod. Project relocation copies only the allowlisted private documents after checking both the old and new project state.

## Data Preparation

Project Setup reports the selected family's game data cache preparation. Completed vanilla preparation remains reusable after ordinary output changes; relevant base source changes and explicit cache clearing still invalidate it. See [Settings](Settings) for the Minimal, Balanced, and Performance cache modes and size limits.

## Limits

Workbench reports unsupported or incomplete coverage instead of inventing relationships across game families. A chart, reference list, or impact result is only as complete as the active provider says it is.

Read-only tools do not replace the owning editor's validation, staging, review, or output writer. Navigating from a finding opens the exact supported record when possible; it does not stage the finding as a change.

Related: [[Project Setup]], [[Editing Workflow]], [[Changes and Apply]], [[Output Safety And Recovery]], and [[Error Codes And Diagnostics]].
