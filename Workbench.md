# Workbench

Workbench is the project hub for navigation, personal organization, read-only analysis, guided proposals, and supported comparison tools. Open it after validating a project. The available cards follow the selected game and the sources that KM Editor can verify.

## Start Here

1. Validate the intended project in [[Project Setup]].
2. Open **Workbench** from the sidebar.
3. Use recents, pins, bookmarks, saved views, or the command palette to reach a known target.
4. Read each tool's coverage and source confidence before treating a result as complete.

Workbench reuses one verified shared project snapshot across Balance Lab, Guided Design, Semantic Merge, Game Tools, and Research Lab. Cache and analysis preparation continue in the background after project validation, but their status appears only in Project Setup so Workbench remains focused on navigation and tools.

Opening Workbench or returning to a prepared tool does not start a duplicate load. Opened tool workspaces retain their selected internal tab and results until the validated project source or completed output changes.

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

## Analysis And Design Tools

| Tool | Main use | Writes game output? |
| --- | --- | --- |
| [[Semantic Explore]] | Search and compare supported Items, Pokemon, and Moves records. | No |
| [[Balance Lab]] | Study trainer, encounter, move, economy, and Pokedex facts. | No |
| [[Guided Design]] | Build provider-reviewed deterministic proposals. | No direct write |
| [[Semantic Merge And Recipes]] | Compare supported Sword and Shield scalar fields and create recipes. | No direct write |
| [[Game Tools]] | Run supported game-specific read-only studies. | No |
| [[Research Lab]] | Compare two user-selected dumps and inspect bounded byte ranges. | No |

```mermaid
flowchart LR
    A["Validated project"] --> B["Workbench capability check"]
    B --> C{"Tool coverage"}
    C -->|Complete| D["Use verified result"]
    C -->|Partial| E["Use covered facts only"]
    C -->|Unavailable| F["Read the stated requirement"]
    D --> G["Navigate to owning editor when supported"]
    E --> G
```

## Identity, Freshness, And Privacy

Every supported target is bound to the selected game, project, build, source layer, and current project revision. A late result from an older project or query is discarded instead of replacing the newer view. Human-readable names are display data; stable record identities decide navigation and comparison.

Personal tools are stored in bounded private application or project documents. Notes, saved views, shortcuts, output profiles, and research annotations are not written into the mod. Project relocation copies only the allowlisted private documents after checking both the old and new project state.

External comparison folders are registered behind temporary opaque handles. Workbench does not return their absolute paths in result records, diagnostics, saved views, or recipes.

## Analysis Tools

Project Setup shows the separate **Project data cache** and **Analysis Tools** progress panels. Preparation continues while you work elsewhere, and completed data is shared by every supported analysis tool. See [[Project Setup]] for progress behavior and [[Settings]] for the three loading modes.

## Limits

Workbench reports unsupported or incomplete coverage instead of inventing relationships across game families. A chart, reference list, or impact result is only as complete as the active provider says it is.

Read-only tools do not replace the owning editor's validation, staging, review, or output writer. Navigating from a finding opens the exact supported record when possible; it does not stage the finding as a change.

Related: [[Project Setup]], [[Editing Workflow]], [[Changes and Apply]], [[Output Safety And Recovery]], and [[Error Codes And Diagnostics]].
