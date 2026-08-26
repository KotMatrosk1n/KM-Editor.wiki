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
| Legends Z-A | Scripted Boss Timeline, Trainer Archetypes, Wild Spawn Explorer, Encounter Compatibility, Alpha Move Distribution, Dex Layout Planning, Move Variant Comparison, Trainer Pool Switching, and Type Effectiveness State | Each module reports its own gaps in runtime ordering, reachability, presentation, selection behavior, or consumer coverage. |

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

## Source And Revision Model

Each query binds to the current project revision and source snapshot. Paging and filtering use query-bound continuation state. If the project, source, or requested module changes, late results do not commit into the new view.

Game Tools uses lean read-only projections and does not require the complete editing model when a smaller verified analysis reader is sufficient. Shared project data is reused across modules, and reopening a prepared module retains its selected view until the project source or completed output changes. This does not expand writer ownership.

## Limits

Game Tools cannot stage, import, export, apply, or write output. Available facts can still be partial, and the tool reports unsupported relationships instead of inferring them.

Related: [[Workbench]], [[Balance Lab]], [[Semantic Explore]], and [[Error Codes And Diagnostics]].
