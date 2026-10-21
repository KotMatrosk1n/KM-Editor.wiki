# Settings

Open **Settings** from the sidebar or [[Welcome Hub]]. The tabs are **Updates**, **Language and Localization**, **Layout and Themes**, **Data Cache**, **Diagnostics**, and **Beta Editors**. Game-specific cache controls follow the selected game, including while Settings is open in the welcome hub.

## Installed Version And Updates

The **Installed version** card shows the version of KM Editor that is currently running. Installed desktop builds silently check for a newer stable release after launch. The check does not open a prompt or interrupt startup.

When an update is detected, Settings receives a gold `!` notice, the status shows the new version, and the primary action becomes **Install Update** or **Open Release**. Choosing that action opens the existing version details and confirmation dialog without checking again. **Not Now** closes only the dialog, so the notice and update action remain available for later.

If no update is already known, **Check for Updates** performs a manual refresh. The status beside the button reports whether the check is running, the app is current, an update is available, or the check failed.

When the native updater is available, **Install Update** downloads the signed update, reports download and installation progress, and normally restarts the app. If the installation succeeds but the automatic restart fails, Settings offers **Restart KM Editor** so the installed version can finish loading.

Before downloading, KM Editor clears its disposable Sword/Shield, Scarlet/Violet, and Legends Z-A caches and releases clean loaded editor data so an old cache does not follow the new build. Source folders and Output Root files are not application cache and are not deleted. Finish or cancel pending editor work before installing an update because the application restarts.

If the native updater is unavailable, KM Editor can fall back to the official GitHub release and keep **Open Release** available for a manual install. See [[Installing And Updating]] for setup behavior, the complete update flow, and troubleshooting.

## Game Data Cache

Open **Data Cache** for the selected family's cache controls and the separate **Analysis Loading** section. Grouping them in one tab does not merge their preferences: cache settings remain per family, while analysis loading remains application-wide.

The cache controls follow the selected game family:

* Sword and Shield use a dedicated Sword/Shield cache family.
* Scarlet and Violet share the S/V cache family.
* Pokemon Legends Z-A uses a separate Z-A cache family.
* Pokemon Legends Arceus uses a separate PLA cache family. See [PLA Data Cache](Legends-Arceus-Data-Cache) for its core and archive catalog policies.

Only the selected family's settings and current size are shown. Changing one family does not change the others. These caches keep disposable, verified base artifacts so supported editors can avoid repeating expensive indexing, catalog, or decompression work across loads.

### Cache Data Flow

The persistent cache accelerates clean base lookups. It is not a snapshot of the layered project and never becomes an output source.

```mermaid
flowchart LR
    A["Base project identity"] --> B["Reusable verified base cache"]
    C["Current Output Root"] --> D["Effective file selection"]
    B --> D
    D --> E["Editor record"]
    E --> F["Reviewed output"]
    F --> C
```

The key distinction is the line from Output Root directly to effective file selection. If a loose output file changes, the editor reads that live layer instead of serving an older output copy from persistent cache. A cache entry can still accelerate the clean base comparison underneath it.

### Cache Modes

| Mode | Persistent contents | Best fit |
| --- | --- | --- |
| Minimal | No persistent project data cache | Lowest disk use, with more work repeated when editors load |
| Balanced | Verified family-specific indexes or catalogs plus warmup state | Recommended for most projects |
| Performance | Balanced data plus additional verified reusable payloads when supported | Fastest repeated loads when more disk space is acceptable |

Warmup prepares commonly used paths in small background batches after a valid project is available. Foreground editor work takes priority, completed entries are skipped, and data outside the selected policy can be released when the mode changes.

### Maximum And Current Size

**Maximum cache size** can be set to `128 MB`, `256 MB`, `512 MB`, `1 GB`, or `2 GB`. The default is `512 MB`. This is a ceiling, not a target. Older reusable entries are evicted as needed, and a payload that cannot fit is loaded on demand instead of forcing the cache past the limit.

**Current cache size** reports the selected family's disposable disk use. Background warmup and editor activity can change that value. **Refresh Cache Size** reads the latest status without changing project data or rebuilding the cache.

Reducing the size limit or changing modes can remove entries that no longer fit the selected policy. The next editor load may take longer while required data is rebuilt.

### Choosing A Mode By Example

* Use **Minimal** for a one-off project or a machine where disk use matters more than repeated load time.
* Use **Balanced** when you move among several editors and want verified archive discovery or the Sword/Shield Placement catalog reused without retaining every larger eligible payload.
* Use **Performance** when you repeatedly reopen data-heavy editors in the same supported project and can spare the configured cache space. The exact extra retained data remains game family specific.

The size limit is still authoritative in Performance mode. If a useful payload does not fit, KM Editor loads it on demand; it does not treat the limit as a suggestion.

### What The Cache Owns

The persistent cache can contain:

* Base archive indexes used to locate virtual files for S/V and Z-A.
* The verified Sword/Shield Placement catalog in supported modes.
* Warmup metadata and status manifests.
* Selected decompressed or parsed base payloads when the game family and mode support them.

It does not own:

* Base RomFS or Base ExeFS source files.
* Files in the Output Root or generated output.
* Pending changes or dirty editor drafts.
* Executable edits or other advanced workflow output.

Output Root data is read as the live project layer and is intentionally outside the persistent base cache key. A newly applied or replaced loose file is therefore not hidden behind an old cached layered copy.

### Refreshing And Clearing

Use **Refresh Cache Size** when you only need an up-to-date size reading. Use **Clear Cache** when:

* A Base RomFS archive was replaced in place.
* Cache diagnostics report an invalid, incomplete, or unreadable entry.
* Base data still appears stale after the selected game and project paths have been confirmed and validated.
* You want to reclaim the selected family's cache storage.

**Clear Cache** first asks for confirmation and shows the current cache size. Confirming removes the selected family's disposable disk cache and releases clean loaded editor data. Pending edits and dirty drafts remain protected. Source folders and Output Root files are not removed, and released editors reload on demand.

If data still looks stale, confirm the selected game, Base RomFS, and Output Root, then use **Validate Paths** in [[Project Setup]]. A supported loose file in Output Root takes precedence over base archive data. If the source archive itself changed and the correct layer is still not shown, clear that family's cache and reopen the editor.

### 3D Model Resolution

Under **Data Cache**, choose Quarter, Half, or Full Resolution for 3D preview textures. This preference applies to every game. Quarter uses 25 percent of each original dimension, Half uses 50 percent, and Full retains the original dimensions. For example, a 1024 by 1024 texture becomes 256 by 256 in a Quarter preview. Saved models, saved textures, and PNG exports retain their original resolution. Lower settings reduce graphics memory use.

## Analysis Loading

Analysis loading controls when Workbench prepares Balance Lab, Guided Design, Semantic Merge, Game Tools, Research Lab, and their shared semantic project snapshot.

| Mode | What users should expect |
| --- | --- |
| Minimal | After Validate Paths, shared project analysis loads. Each individual tool prepares the first time it is opened. |
| Balanced | Tools prepare one at a time during available idle time. This is the recommended default. |
| Performance | After shared project analysis is ready, all independent tools can prepare without the one-at-a-time idle limit. This can use more processor and memory capacity until preparation finishes. |

The analysis loading choice is one persistent application-wide preference. It is not stored separately for each game. Game data cache mode and size remain separate for each game family.

Foreground work takes priority. Opening a tool never launches a second copy of an identical project load, and switching among prepared tools retains their selected tabs and results.

Project Setup shows the **Analysis Tools** panel beside the selected project's cache status. It reports each system as waiting, loading, ready, or failed while preparation continues in the background. Prepared data remains valid until launch state, the validated project source, or completed output changes. Pending editor changes can update lightweight overlays without forcing the shared source data to be decoded again.

## Editor Layout

Layout controls appear above the theme choices in **Layout and Themes**.

The **Layout** setting offers two arrangements:

* **Classic** keeps list and detail panes beside each other while both remain usable, then stacks dense editors before either pane becomes cramped. It is the default for new installations.
* **Focused** places the searchable record browser above the selected record so details and editing controls can use the full editor width.

Focused adapts standard record editors plus the Pokemon, Dex Layout, ExeFS, Dump Importer, and Royal Candy surfaces. Workflow pages that already use a purpose-built horizontal structure keep that arrangement.

Changing the layout updates the interface immediately and is remembered across launches. It does not stage a project change or rewrite project files. Both layouts continue to stack responsively in narrow windows. Editor tables keep horizontal scrolling inside their own surface instead of widening the page.

## Themes

Classic is the original deep navy, gold, and violet appearance and remains the default. Renegade uses black and graphite surfaces with crimson accents. Royal uses ivory and porcelain surfaces with champagne and gold details.

Additional choices are **Sovereign**, **Arcane**, **Relic**, **Sword and Shield**, **Scarlet and Violet**, and **Legends Z-A**. Themes change presentation; selecting a game-themed palette does not switch the active project.

Theme changes apply immediately, persist across sessions, and require no restart. High contrast, color-safe cues, reduced motion, and forced colors continue to compose with or override the selected theme.

## Item Visibility

The Items **Show Unused Items** preference defaults unchecked and remembers explicit changes across output refresh, project changes and restart.

## Personalization And Workspace Preferences

Below the themes, appearance controls adjust high contrast, color-safe status cues, reduced motion, type scale, and interface density. There is no separate Personalization tab. These preferences do not change game data, output formats, stored record values, or editor validation.

The workspace also supports customizable shortcuts, private notes, bookmarks, saved views, output profiles, and a replayable feature tour. Project-scoped items stay with the validated project identity. Application-scoped preferences, recent projects, and shortcuts can survive restart.

Community locale packs can replace KM-owned interface text only after they pass schema, key, placeholder, Unicode, and size checks. They do not become a game-text language and never rewrite message data in a project. An invalid pack is isolated without discarding unrelated settings.

## Diagnostics And Memory

**Diagnostics** shows private RAM, committed memory, and GPU-local VRAM attributed to this KM Editor instance, its workers, and the interface renderer. These are application readings, not total machine or adapter usage. Unsupported measurements appear unavailable; on integrated graphics, GPU-local memory can come from shared system memory.

Independent checkboxes show RAM and VRAM in the page header. When both are enabled, VRAM appears below RAM beside the page title while the selected game remains centered. The header and Diagnostics share one sampler, which pauses while hidden.

Disposable idle worker caches can be released sooner under memory pressure and reload when needed. Pending work, session state, and active operations are retained; a lower idle memory reading does not mean staged edits were discarded.

Performance diagnostics are opt-in and session-only. They classify each request as **Successful**, **Expected rejection**, or **Unexpected failure**. Canceled, superseded, unsupported, and safely blocked requests are expected rejections and do not by themselves indicate damaged output.

**Copy raw summary** creates a content-blind schema-2 summary with command names, rounded timing aggregates, and outcome counts. It includes no project payloads or error details and is never sent automatically.

## Beta Editors

**Show Beta Editors** is saved between launches and defaults to off. After successful path validation, enable it to reveal [[Gameplay Settings]] for supported builds and [Trainer Whiteout](Trainer-Whiteout) and [Trainer Dynamax](Trainer-Dynamax) for Sword and Shield. Scarlet, Violet and Legends Z-A also require a valid support folder before editor groups appear. This preference controls navigation visibility; it does not change game data. [[3D Model Editor]] and [[Sound Studio]] are available under Tools for every game without this preference.

## Interface Language

The included interface languages are English, Spanish, French, German, Russian, Ukrainian, and Simplified Chinese. English is the fallback when translated interface text is unavailable.

Selecting a language updates KM Editor's interface immediately and remembers the choice for later launches. Loaded workflows that use game message tables release and reload their language-dependent display data as needed. The selection also supplies the default requested game-text language for ordinary language-backed workflows, but it does not create a pending change or rewrite project files.

Z-A Text is the important exception. Its in-editor language control can browse any of the 11 supported Z-A game-text languages independently. Z-A Game Dump Text similarly defaults to all 11 languages or can export one explicit language. Changing either control does not change KM Editor's interface language.

### What Changes

* Navigation, headings, buttons, status text, and tooltips owned by KM Editor.
* Project Setup, Settings, Changes, output plan, and diagnostics panel labels.
* Shared editor controls and field labels with shipped translations.
* Game Dump, Dump Importer, cache controls, and supported advanced editor controls.
* Display names from a matching game message table when that language is available in the selected project.

### What Remains Project Data

* File and archive paths.
* Record IDs, field keys, pending edit payloads, and other technical identifiers.
* Exact paths, identifiers, and values inside diagnostics, although known diagnostic wording can be translated.
* Names or text stored by a mod when no matching game language value exists.

Game names are looked up from supported message tables, not machine translated. If the matching table is unavailable, English game text or a raw value can remain on screen. This can legitimately produce translated controls beside English or technical game data.

```mermaid
flowchart LR
    A["Selected interface language"] --> B["KM-owned labels and messages"]
    A --> C["Default game-text request"]
    D["Z-A Text or Game Dump language choice"] --> E["Explicit Z-A game-text request"]
    C --> F["Resolved project message data"]
    E --> F
    B --> G["Rendered editor"]
    F --> G
    H["Raw IDs, paths, and stored values"] --> G
```

For example, a French interface can show a translated **Stage** button beside an English move name when the project does not provide the matching French message table. The button belongs to KM Editor; the move name belongs to the selected project. Changing the interface language must not rewrite either the move ID or the project message data.

If a normal KM Editor button or heading remains in the wrong language, report the screen and selected language. If only an editable game value remains unchanged, that is usually expected. [[Text Viewer]] can be used to inspect actual game message data, and [[Error Codes And Diagnostics]] explains why technical values remain raw in reports.

## Related Pages

* [[Installing And Updating]]
* [[Project Setup]]
* [[Editing Workflow]]
* [[Workbench]]
* [[Scarlet And Violet Data Cache|Scarlet-and-Violet-Data-Cache]]
* [[Legends Z-A Data Cache|Legends-Z-A-Data-Cache]]
* [[Text Viewer]]
* [[Error Codes And Diagnostics]]

## Prepared Cache Reuse

Sword and Shield, Scarlet and Violet, Legends Z-A, and Legends Arceus reuse matching prepared data after reopening projects. Retained categories, archive catalogs, and larger payloads depend on the family and selected mode. Missing or invalid files are rebuilt, and base cache identity remains separate from live Output Root edits. Clear only the selected family's cache when you deliberately want to rebuild it.

## Editor Categories

Customize category names, category order, editor order, and editor placement, or create your own categories. Preferences use stable editor identities, so moving or renaming a category does not change game availability, drafts, or output ownership. Beta remains fixed, and original categories cannot be deleted.

**Restore Original Categories** asks for confirmation before resetting the saved arrangement. For example, moving a frequently used editor into a custom category changes navigation without enabling it for an unsupported game. Each editor has a distinct icon shared by sidebar entries and workflow cards.
