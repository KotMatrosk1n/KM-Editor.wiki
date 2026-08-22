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

| Game family | Available module | What it studies |
| --- | --- | --- |
| Scarlet and Violet | Tera Raid Analysis | Verified raid records and supported source-backed facts. |
| Legends Z-A | Scripted Boss Timeline | Verified controller stages, phases, action context, and owning encounters or moves. |
| Legends Z-A | Trainer Archetypes | Verified trainer and party patterns without inferring unsupported story order. |
| Legends Z-A | Wild Spawn Explorer | Verified encounter, spawner, and placement facts. |
| Legends Z-A | Move Variant Comparison | Supported Normal, Plus, and Boss move variant facts. |

The catalog also lists research-gated or unavailable areas for Sword and Shield, Scarlet and Violet, and Legends Z-A. Their presence is a capability statement, not a claim that results exist.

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

Game Tools uses lean read-only projections and does not require the complete editing model when a smaller verified analysis reader is sufficient. This does not expand writer ownership.

## Limits

Game Tools cannot stage, import, export, apply, or write output. Available facts can still be partial, and the tool reports unsupported relationships instead of inferring them.

Related: [[Workbench]], [[Balance Lab]], [[Semantic Explore]], and [[Error Codes And Diagnostics]].
