# Semantic Explore

Semantic Explore provides read-only search, record details, project-layer comparison, verified references, impact summaries, and ownership views for supported Items, Pokemon personal records, and Moves in Sword and Shield, Scarlet and Violet, and Legends Z-A.

## How To Use It

1. Validate the project and open [[Workbench]].
2. Open **Explore** or use entity lookup from the command palette.
3. Search by a readable label or stable identifier.
4. Select only the records and facts you want to compare.
5. Choose Base, Layered, or supported Pending data.
6. Use **Open** only when the result provides an exact guarded route to its owning editor.

Curated selections survive paging and filtering. Loading another page does not silently add its records to the current comparison.

## Supported Model

| Area | Current semantic coverage |
| --- | --- |
| Items | Verified scalar item facts exposed by the selected game family's Items provider. |
| Pokemon | Verified personal fields plus supported evolution, learnset, and machine relationships. |
| Moves | Verified move scalar facts and relationships exposed by the family provider. |
| Other editor domains | Explicitly partial or unavailable unless a provider registers exact meaning. |

Base is the clean source. Layered is the current effective project after supported Output Root overrides. Pending adds only changes that can be projected safely from the current edit session. A pending field outside semantic coverage makes that portion partial; it does not turn an unknown value into a guessed comparison.

```mermaid
flowchart LR
    A["Base record"] --> D["Comparison"]
    B["Layered record"] --> D
    C["Supported pending projection"] --> D
    D --> E["Exact changed fields"]
    D --> F["Verified references"]
    D --> G["Ownership and impact"]
```

## References And Impact

References are included only when the current game provider proves the relationship. Examples include supported Pokemon learnset references to Moves, evolution targets to Pokemon, and machine Items to Moves. Missing domains or relationships remain visible as coverage gaps.

The adaptive inspector can show Compare, References, Impact, Provenance, and Notes tabs when the selected record supports them. These views explain current evidence; they do not claim a complete strategy graph, acquisition route, script consumer graph, or cross-game field model.

Automatic semantic Inspector loading is limited to root Items, Pokemon, and Moves records when the active provider advertises entity coverage for that domain. Child records and unsupported editor kinds do not send automatic semantic requests. Explicit Semantic Explore remains available for user-requested queries.

## External Mod Comparison

External comparison accepts one user-selected mod folder for the initial request. Later pages use a temporary comparison handle. The selected path is not retained in the interface, and a project revision change or expired comparison requires selecting the folder again.

KM Editor rejects project overlap, linked traversal, reserved output metadata, unsupported layouts, and a source that changes while its index is being built.

## Safety And Limits

Semantic Explore is read only. It cannot stage, apply, merge, clean up, or package game data. Results and cursors bind to the exact project revision and query, and stale or oversized work fails closed.

Related: [[Workbench]], [[Balance Lab]], [[Semantic Merge And Recipes]], and [[Editing Workflow]].
