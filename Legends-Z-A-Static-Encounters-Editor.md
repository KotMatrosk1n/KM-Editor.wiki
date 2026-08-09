# Legends Z-A Static Encounters Editor

KM Editor does not expose a separate Legends Z-A Static Encounters editor. In Z-A, an encounter becomes safely editable through the spawner or scripted-boss consumer that proves how the game reaches it.

## Where To Edit An Encounter

```mermaid
flowchart TD
    A["Encounter you want to change"] --> B{"Referenced by a supported spawner?"}
    B -->|Yes| C["Open Wild Encounters"]
    B -->|No| D{"Verified primary boss controller?"}
    D -->|Yes| E["Open its Boss Actions panel in Wild Encounters"]
    D -->|No| F["Definition remains unavailable for editing"]
```

Use [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] for active scripted encounters backed by supported spawners. The selected row can expose its Pokemon payload, linked placement, spawner population, boss strength multipliers, or verified boss action selectors according to the storage that actually owns each value.

## Technical Boundary

An encounter definition by itself does not prove that any runtime path consumes it. Presenting every unreferenced definition as a static encounter would make inactive data look usable and could assign the wrong owner to a write. KM Editor therefore keeps unreferenced definitions out of the editable list instead of guessing.

See also: [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
