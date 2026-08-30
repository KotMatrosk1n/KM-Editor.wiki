# Guided Design

Guided Design builds deterministic, provider-reviewed proposals from selected targets, constraints, pins, and a seed. It previews exact before and after values without writing output.

## How To Use It

1. Validate a project and open **Workbench > Guided Design**.
2. Choose a supported design domain.
3. Search and select exact target records.
4. Set the available constraints and any Plando pins.
5. Enter or inspect the deterministic seed.
6. Build the preview and review its coverage, findings, affected records, and exact values.
7. Export spoiler JSON when you need a portable record of an importable proposal.

The preview binds to the current project, source revision, output mode, output profile, Output Root, and current authoring state. Changing those inputs makes the old preview stale.

## Current Provider Coverage

| Game family | Supported proposal areas |
| --- | --- |
| Sword and Shield | Encounter levels, primary item prices, and Pokemon base-stat shuffling. |
| Scarlet and Violet | Trainer levels and EV archetypes, encounter levels and native relative weights, primary item prices, and Pokemon base-stat shuffling. |
| Legends Z-A | Trainer levels and EV archetypes, encounter levels and source-backed native weights, primary item prices, existing verified level-based evolution rows, and Pokemon base-stat shuffling. |

Only eligible real rows enter a proposal. A provider reports partial or unavailable coverage when it cannot prove a writable slice.

Every finite field choice comes from the complete verified provider catalog for the active game and proposal. Fixed proposals retain their complete required field set. Pokemon base-stat shuffle can use a verified subset of HP, Attack, Defense, Special Attack, Special Defense, and Speed, but at least two fields must remain selected. Comma-separated technical field keys are not accepted.

## Pins And Seeds

Pins preserve exact requested choices inside the generated proposal. The seed makes the supported design operation deterministic against the same verified inputs. It is not a promise that the same seed will produce the same proposal after the project source, eligible target set, or constraints change.

```mermaid
flowchart LR
    A["Exact eligible targets"] --> E["Provider-reviewed proposal"]
    B["Constraints"] --> E
    C["Plando pins"] --> E
    D["Seed"] --> E
    E --> F["Exact before and after values"]
    E --> G["Findings and coverage"]
    E --> H["Optional disabled import"]
```

## Import Boundary

When import is offered, Guided Design creates one ordinary disabled, nonactive named change set. It does not apply output. Named Change Set management is currently hidden, so an imported proposal is not a complete user-facing apply path.

Race export is unavailable because the current format does not provide a reviewed replay and spoiler-hiding contract.

## Safety And Limits

Existing game-family writers remain responsible for final field meaning, staging, planning, and output. Generated batches are bounded and atomic at the proposal level. Unsupported designer behavior remains unavailable instead of receiving inferred mechanics.

Related: [[Workbench]], [[Balance Lab]], [[Randomizer]], and [[Editing Workflow]].
