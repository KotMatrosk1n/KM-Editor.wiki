# Game Tools

Game Tools is a read-only Workbench catalog for game-specific analysis that does not fit a shared cross-game editor model. The catalog keeps all tool areas visible, but opens results only for modules whose current source coverage is verified.

## How To Use It

1. Validate a project and open **Workbench > Game Tools**.
2. Select an available module for the current game.
3. Search, sort, and filter the loaded records.
4. Select the exact records and facts you want to compare.
5. Choose a numeric chart measure or open complete record details.
6. Follow a guarded record link to the owning editor when available.

The comparison table keeps shared fact columns sticky and identifies duplicate names with stable record details.

## Available Modules

| Game family | Verified read-only modules | Important limit |
| --- | --- | --- |
| Sword and Shield | Reward Ecosystem, ExeFS Compatibility, Dynamax Adventures Analysis, Royal Candy Progression, Battle Cafe Rewards, and BGM and Event Assignments | Runtime acquisition order, patch interactions, complete route generation, complete progression evaluation, scene availability, and script-level audio resolution are not claimed. |
| Scarlet and Violet | Tera Raid Analysis, Packed and Loose Sources, Event Data Comparison, Scene Placement Fields, and Type Effectiveness State | Progression and rotation, decoded arbitrary source content, unmapped event fields, unowned scene fields, Stellar behavior, and runtime effect resolution remain outside coverage. |
| Legends Z-A | Scripted Boss Timeline, Trainer Archetypes, Wild Spawn Explorer, Encounter Compatibility, Alpha Move Distribution, Dex Layout Planning, Move Variant Comparison, Trainer Pool Switching, Type Effectiveness State, Static Map Markers, Named Flag and Work Catalog, and Pokemon Resource Catalog | Each module reports its own gaps in runtime ordering, reachability, presentation, selection behavior, or consumer coverage. Catalogs describe stored data, not live save state or complete runtime behavior. |

Stellar Behavior remains visible as unavailable because its mechanics are not proven independently of the stored S/V type chart. The other listed modules are verified but intentionally partial. An individual module can still be unavailable when its required source or exact build is missing.

```mermaid
flowchart LR
    A["Game Tools catalog"] --> B{"Module status"}
    B -->|Available| C["Load bounded records"]
    B -->|Research gated| D["Show coverage requirement"]
    B -->|Unavailable| E["Keep module closed"]
    C --> F["Compare selected facts"]
    F --> G["Open exact owning record"]
```

## Legends Z-A Catalogs

These three catalogs expose existing source records without granting write ownership:

| Catalog | Stored facts | Source and limits |
| --- | --- | --- |
| Static Map Markers | Point type, name, physical row, and finite X, Y, Z coordinates | Reads `world/ik_scene/ui/map_icon_scene_point_/map_icon_scene_point_0.trscn`. A stored marker does not prove that an icon is currently visible, reachable, or active. |
| Named Flag and Work Catalog | Flag or work-variable kind, stored name, physical row, and source file | Reads the event, system, temporary, quest-work, system-work, temporary-work, and Momiji-work catalogs under `ik_event/bin/flag/`. Names are definitions, not current save values or a proven list of script consumers. |
| Pokemon Resource Catalog | Species, form, gender, model, material, configuration, animation, locator, icon, and defense references where stored | Reads supported version 6 of `ik_pokemon/catalog/catalog/poke_resource_table.trpmcatalog`. A path reference does not prove that the referenced asset exists or is used in a particular scene. |

For example, select a Pokemon resource row by species, form, and gender, then compare its model and animation references with another row. This can reveal that two identities refer to different assets, but it does not add the form to Pokemon Data or replace its model. Likewise, finding a named flag gives you its catalog identity, not permission to toggle progression.

The readers reject unsupported schema shapes, invalid offsets, unsafe paths, non-finite coordinates, and oversized collections where applicable. An unavailable catalog reports its own source failure without disabling unrelated Game Tools.

## Source And Revision Model

Each query binds to the current project revision and source snapshot. Paging and filtering use query-bound continuation state. If the project, source, or requested module changes, late results do not commit into the new view.

Game Tools uses lean read-only projections and does not require the complete editing model when a smaller verified analysis reader is sufficient. Shared project data is reused across modules, and reopening a prepared module retains its selected view until the project source or completed output changes. This does not expand writer ownership.

## Limits

Game Tools cannot stage, import, export, apply, or write output. Available facts can still be partial, and the tool reports unsupported relationships instead of inferring them.

Related: [[Workbench]], [[Balance Lab]], [[Semantic Explore]], and [[Error Codes And Diagnostics]].
