# Semantic Merge And Recipes

Semantic Merge compares supported field-level changes from two user-owned Sword and Shield mods. It shows Base, Mod A, Mod B, current Layered, Pending, and proposed values so you can resolve exact scalar conflicts without falling back to whole-file replacement.

This Workbench workflow compares supported semantic snapshots and recipes. To combine installed mod folders, archives or executable patches, use [Mod Merger](Mod-Merger), which has its own Basic and Advanced review.

## How To Use It

1. Validate a Sword and Shield project and open **Workbench > Semantic Merge**.
2. Select two physically separate user-owned mod folders.
3. Choose the supported domain, select fields from its complete active capability catalog, and choose the exact records to compare.
4. Review Base, Mod A, Mod B, current, Pending, and proposed values.
5. Choose a supported resolution for each conflict.
6. Export a `.kmrecipe` when the provider offers a fresh portable recipe.

The current vertical slice covers provider-owned scalar fields for Items, Pokemon personal data, and Moves. Structural collections, opaque files, and other game families remain unavailable.

## Field-Level Ownership

```mermaid
flowchart LR
    A["Clean Base field"] --> D["Semantic comparison"]
    B["Mod A field"] --> D
    C["Mod B field"] --> D
    E["Current Layered or Pending value"] --> D
    D --> F["Explicit proposed value"]
    F --> G["Disabled import or recipe"]
```

A row appears only when the owning provider can identify the same field and prove its writable meaning. Human-readable names do not establish identity. Unsupported rows stay outside the merge instead of being copied as opaque bytes.

The field selector is built from the complete active capability domain, not only the currently loaded result page. Recipe compatibility filtering includes **Compatible**, **Already applied**, **Conflict**, and **Unsupported** when those states are present.

## Recipe Files

A `.kmrecipe` contains fresh provider-backed scalar operations from one supported domain. It omits absolute paths, project identities, timestamps, source bytes, and private workspace metadata.

Before import, KM Editor checks the schema, canonical paths, duplicate targets, exact Base preimages, and current project preimages. A compatible recipe creates a disabled named change set and does not write output.

Named Change Set management is currently hidden, so recipe import is not a complete user-facing apply path. Recipe export remains useful for reviewing and carrying supported field intent without bundling a mod folder.

## Source Privacy And Freshness

Absolute source paths are accepted only when each comparison source is opened. Later pages use temporary opaque handles. Preview and import reobserve both sources and the active project. If a source, project revision, output mode, or pending composition changes, the stale result is rejected.

## Limits

Semantic Merge currently supports Sword and Shield only. It does not support Scarlet and Violet, Legends Z-A, structural collection merging, arbitrary fallback, headless automation, or direct output apply.

Related: [[Workbench]], [[Semantic Explore]], [[Mod Merger]], and [[Changes and Apply]].
