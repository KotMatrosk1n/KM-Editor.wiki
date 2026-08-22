# Research Lab

Research Lab compares exactly two user-selected game-data folders, pages changed files, calculates bounded changed ranges, and shows small byte windows for selected findings. It is a controlled read-only comparison surface, not a general hex editor.

## How To Use It

1. Validate a project and open **Workbench > Research Lab**.
2. Register two physically distinct source folders that you own and are allowed to inspect.
3. Start the comparison and page through changed files.
4. Select exact files and ranges for detail.
5. Inspect the bounded byte window and source confidence.
6. Add a private annotation to a reviewed finding or safe source-relative range when needed.

Search, sort, file selection, and byte-window requests stay explicit. Loading more findings does not silently add them to the curated comparison.

## Comparison Model

```mermaid
flowchart LR
    A["Registered source A"] --> C["Bounded file comparison"]
    B["Registered source B"] --> C
    C --> D["Changed files"]
    D --> E["Exact changed ranges"]
    E --> F["Small ephemeral byte window"]
    E --> G["Private annotation target"]
```

The two roots are represented by temporary opaque handles after registration. Results use safe source-relative paths, hashes, counts, and bounded bytes. Absolute source paths do not return to the interface or enter annotations.

Every comparison binds to the current project revision, both source snapshots, and the exact query. A source that changes during comparison invalidates the result.

## Annotations

Research annotations are private project data. A target can be an exact semantic snapshot, a reviewed finding, or a safe source-relative byte range. Editing changes only the annotation text and tags; it never rewrites the target.

When the bound source revision no longer matches, the annotation remains visible as stale. KM Editor does not silently attach it to similar bytes or a record with the same display name.

## Extension Catalog

Research Lab can display immutable descriptors for host-registered read-only extensions. The catalog cannot discover or execute arbitrary scripts, assemblies, helpers, or manifests. Writable extensions are unavailable.

## Safety And Limits

Research Lab does not decode unknown bytes into editable fields, infer ownership without a provider, stage changes, export a mod, or write game output. Comparisons, result pages, files, ranges, byte windows, annotations, and source registrations all have explicit bounds.

Do not use Research Lab to share copyrighted dumps or another person's files. Public issue reports should include only safe diagnostics and the smallest legal description needed to reproduce a problem.

Related: [[Workbench]], [[Semantic Explore]], [[Error Codes And Diagnostics]], and [[Project Setup]].
