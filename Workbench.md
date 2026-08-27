# Workbench

Workbench is the project hub for navigation, personal organization, read-only analysis, guided proposals, and supported comparison tools. Open it after validating a project. The available cards follow the selected game and the sources that KM Editor can verify.

## Start Here

1. Validate the intended project in [[Project Setup]].
2. Open **Workbench** from the sidebar.
3. Use recents, pins, bookmarks, saved views, or the command palette to reach a known target.
4. Watch **Analysis preparation** when the project is still preparing shared read-only data.
5. Read each tool's coverage and source confidence before treating a result as complete.

Workbench prepares one verified shared project snapshot, then reuses it across Balance Lab, Guided Design, Semantic Merge, Game Tools, and Research Lab. The selected loading mode controls when tool preparation begins. Foreground work takes priority, and completed preparation remains valid until a project source or completed output changes.

Opened tool workspaces stay mounted while you move among them or leave Workbench. Returning to a tool restores its selected internal tab and loaded results instead of starting the same load again. Changing the validated project or producing new output resets the retained analysis state so it cannot describe an older source.

## Navigation And Personal Tools

| Tool | Purpose |
| --- | --- |
| Back and Forward | Move through committed workspace locations while pruning targets that are no longer available. |
| Command palette | Search available commands and supported semantic entities without duplicating ordinary sidebar navigation. |
| Record tabs | Keep exact stable records available while the current editor can still verify their identity, and block closing a tab whose draft is not safely stored or discarded. |
| Recents, pins, and bookmarks | Reopen project-scoped targets through the same guarded navigation used by editors. |
| Saved views | Store a supported Workbench view and its bounded configuration. |
| Notes | Attach private text to an exact stable target. |
| Output profiles | Remember project output choices and activate them through reviewed project relocation. |
| Capability discovery | Show whether a project feature is available, blocked, partial, or unavailable. |

Text currently supports section navigation rather than record tabs because its writable identity includes an exact source file and line that the shared workspace location does not yet store.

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

## Analysis Preparation

The progress panel reports shared project data plus the preparation state of each analysis system. Its completed count and percentage advance only when a real preparation unit finishes, and Ready appears only after every required unit is ready. [[Settings]] provides three plain-language modes:

| Mode | Behavior |
| --- | --- |
| Reduced resource use | Prepare shared project data at project open, then prepare each tool the first time it is opened. |
| Balanced | Prepare tools one at a time during available idle time. This is the recommended default. |
| Fastest loading | Queue preparation immediately and use more processor and memory capacity until the tools are ready. |

The modes change when work starts, not what the tools are allowed to read. Preparation is bounded and shared rather than running duplicate loads for the same project.

## Limits

Workbench reports unsupported or incomplete coverage instead of inventing relationships across game families. A chart, reference list, or impact result is only as complete as the active provider says it is.

Read-only tools do not replace the owning editor's validation, staging, review, or output writer. Navigating from a finding opens the exact supported record when possible; it does not stage the finding as a change.

Related: [[Project Setup]], [[Editing Workflow]], [[Changes and Apply]], [[Output Safety And Recovery]], and [[Error Codes And Diagnostics]].
