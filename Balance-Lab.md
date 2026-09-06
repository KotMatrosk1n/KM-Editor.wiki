# Balance Lab

Balance Lab is a read-only Workbench tool for comparing supported trainer, encounter, move, economy, and Pokedex facts. It helps reveal patterns in the active project without generating changes or deciding what is balanced for you.

## How To Use It

1. Validate a project and open **Workbench > Balance Lab**.
2. Choose Base, Layered, or supported Pending data.
3. Select a study.
4. Search for exact records and choose the records and facts to compare.
5. Select the numeric metric, series, and ordering.
6. Open a finding in its owning editor when an exact route is available.

Charts, value labels, and records share one keyboard-accessible horizontal region when the selected comparison is wider than the panel.

Record search covers the complete prepared study, including choices outside the visible page. Metric counts describe that prepared catalog; full record details load when selected. This does not extend a study beyond the source coverage listed below.

## Studies

| Study | Examples of covered facts | Important limit |
| --- | --- | --- |
| Trainer Progression | Trainer and party levels, ranks where stored, and party composition facts. | A rank or editor order does not prove complete story order. |
| Encounter Distribution | Stored slots, levels, native percentages, or verified relative weights. | Eligibility, reachability, weather, scripts, and count caps can change real availability. |
| Move Balance | Stored power, accuracy, timing, and other provider-backed move facts. | The Lab does not infer complete move consumers or strategy value. |
| Economy | Supported item price and related source-backed values. | Values do not prove acquisition routes, reward flow, or equal currency meaning across games. |
| Pokedex Evolution | Pokedex placement and verified evolution facts. | The study does not prove overall obtainability or evolution reachability. |

Every fact is marked verified, derived, or unknown. A derived encounter share appears only when the provider proves the denominator and native weight meaning.

```mermaid
flowchart LR
    A["Selected study and layer"] --> B["Game-family provider"]
    B --> C["Verified facts"]
    B --> D["Derived facts with stated rule"]
    B --> E["Unknown or unavailable facts"]
    C --> F["Chart and findings"]
    D --> F
    E --> F
```

## Exact Navigation

A supported finding can identify a trainer party slot or encounter slot, not just its parent record. KM Editor loads the owning workflow, rechecks the record and subrecord, reconciles filters, and commits the navigation only if the same target is still present.

Opening a finding never creates a draft. Make and stage any desired change in the owning editor.

## Safety And Limits

Balance Lab is not a randomizer, optimizer, writer, merge engine, or automatic recommendation system. Coverage can be complete, partial, or unavailable for each study and project. The Lab keeps unsupported relationships explicit.

Related: [[Workbench]], [[Semantic Explore]], [[Guided Design]], and [[Changes and Apply]].
