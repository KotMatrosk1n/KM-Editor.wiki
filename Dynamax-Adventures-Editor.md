# Dynamax Adventures Editor (WIP)

The Dynamax Adventures editor is back in Advanced Editors as a cautious WIP for scalar fields. It can inspect the Adventure Pokemon roster and edit the fields that currently look safe: level and IV generation values. It is not a full Pokemon swapper yet, because DA is not a normal "edit one RomFS table and go" workflow.

That caution is intentional. The game builds DA Pokemon through a route generation path, then carries selected Pokemon through runtime session objects, command cache records, route/hash records, launch objects, and nesthole selected payload messages. Species or form edits can look perfectly sensible in the loose table and still leave the runtime state disagreeing with itself. That is how you get the classic Max Lair special: save prompt, black screen, lobby, regret.

## Current Status

- Available from Advanced Editors when the project has valid Sword/Shield base RomFS and base ExeFS paths.
- Reads the base or LayeredFS Adventure Pokemon table.
- Shows Pokemon identity, moves, IV summaries, ability roll, Gigantamax state, source layer, and vanilla restore information.
- Only scalar generation fields are editable right now.
- Identity and route/session fields stay hidden until KM Editor can rebuild the matching runtime/session payloads safely.

## What It Shows

- Adventure Pokemon records from `romfs/bin/appli/chika/data_table/underground_exploration_poke.bin`.
- Species, form, level, ball, ability roll, Gigantamax state, game version, shiny roll, single capture flag, story progress gate, OT gender, moves, IV behavior, and source provenance where mapped.
- Vanilla Pokemon snapshots for restore planning when the base table is available.
- Source layer and file state so it is clear whether a row comes from the base game or an existing LayeredFS override.

## What You Can Edit

The currently supported edit surface is deliberately narrow:

| Field | Status | Why |
| --- | --- | --- |
| Level | Supported | The known command/session identity checks do not compare level. |
| Guaranteed perfect IV count | Supported | Treated as scalar generation data. |
| Attack IV override | Supported | Treated as scalar generation data. |
| Defense IV override | Supported | Treated as scalar generation data. |
| Sp. Atk IV override | Supported | Treated as scalar generation data. |
| Sp. Def IV override | Supported | Treated as scalar generation data. |
| Speed IV override | Supported | Treated as scalar generation data. |

These fields still go through the normal staged flow:

1. Open Dynamax Adventures from Advanced Editors.
2. Pick an Adventure row.
3. Start an edit session.
4. Save the scalar field changes.
5. Review in [[Changes and Apply]].
6. Apply to LayeredFS output.

## What Is Not Supported Yet

The following fields are visible as loaded data, but not exposed as editable controls:

| Field family | Status | Why it is blocked |
| --- | --- | --- |
| Species and form | Blocked | They are checked against command/session identity data, not only the loose table. |
| Gigantamax state | Blocked | It is part of the same identity comparison path as species/form. |
| Moves | Blocked | All four move slots are required, and moves are carried through built Pokemon wrappers. |
| Ability roll | Blocked | It is derived from rows, but not yet proven safe through the full session and save path. |
| Ball, version, shiny, single capture, story gate, OT gender | Blocked | These fields overlap session, display, capture, or progression behavior that has not been fully mapped. |

Zero move slots are invalid for DA Pokemon. Earlier experiments that cleared moves could freeze the game, so any future move editor must keep every move slot populated with a usable move.

## Why DA Is Different

Most encounter editors write one table that the game reads directly. Dynamax Adventures has several more layers.

```mermaid
flowchart TD
    A["Adventure table row"] --> B["Route generation"]
    B --> C["Generated route buffer"]
    C --> D["Selected Pokemon object"]
    D --> E["Selected Pokemon payload"]
    E --> F["Launch and nesthole messages"]

    G["gpoke and selected command data"] --> H["Selected command objects"]
    H --> I["Object 2 launch blob"]
    H --> J["Object 4 route/hash blob"]
    J --> K["Selected manager route/hash records"]
    I --> F
    K --> F

    C -. "must agree with" .- H
    D -. "must agree with" .- K
```

The loose table matters, but by the time the player starts an Adventure the game is no longer using only that table. It has already materialized Pokemon wrappers, selected one route/slot object, projected selected payloads, and checked command/session records.

## File And Data Map

| Surface | What it contains | Current understanding |
| --- | --- | --- |
| `romfs/bin/appli/chika/data_table/underground_exploration_poke.bin` | Base DA rental roster rows | Parsed and editable for fields that are currently safe. |
| `exefs/main` hardcoded DA mirrors | Static summary/mirror data and validator branches | Known to matter for identity edits, but mirror patching alone is not enough. |
| Runtime generated route buffer | Built Pokemon wrappers for route/slot choices | Confirmed route/slot wrapper storage. |
| Selected command object 1 | Pokemon identity bundle | Participates in identity verification. |
| Selected command object 2 | `0x110` launch blob family | Serialized into launch/battle state. |
| Selected command object 3 | `0x1C8` object family | Used by selected/battle/UI consumers. |
| Selected command object 4 | `0x10A` route/hash/session blob | Parsed into selected manager route/hash records. |
| Selected command object 5 | `0x188` object family | Forwarded into session and matching setup. |
| BCAT `gpoke` request path | Delivery and cache request for command resources | The game requests it, but table edits by themselves do not regenerate its command objects. |

The base DA roster is not the same thing as normal raid distribution BCAT. Known split:

- `underground_exploration_poke.bin` is the normal DA rental roster table.
- BCAT `dai_encount` is an event/crystal raid archive with a distribution wrapper.
- BCAT `normal_encount*`, `drop_rewards`, and `bonus_rewards` are normal raid distribution archives, not the base DA roster.

## Runtime Findings

The rest of this page is the research map. It is intentionally more technical than the normal editor flow so future DA work starts from the same facts instead of rediscovering them.

The current model is built from static analysis, executable disassembly, and read only runtime sampling.

### Generation

| Address | Role |
| --- | --- |
| `0x15DCED0` | Active route slot materializer. Allocates a fresh `0xB8` Pokemon wrapper for route slots. |
| `0x15DC8C0` | Row picker. Chooses rows from `underground_exploration_poke.bin` and records generation time duplicate guard data. |
| `0x15DD330` | Complete row to wrapper rebuild. Applies species, form, level, ability, Gigantamax state, shiny behavior, IVs, moves, and other row fields. |
| `0x15D8F30` | Snapshots current selected command IDs and clears stale generated route slot IDs. It does not rebuild selected command objects. |
| `0x110E660` | Current selected ID snapshot helper used by the clearing path. |

This is why level and IV fields are plausible scalar edits: they are consumed by the row to wrapper builder but are not the known identity gate. It is also why arbitrary identity edits are harder: changing the loose row does not rebuild every later command and session object.

### Generated Route Buffer

The generated route buffer now has a stable slot formula:

```text
routeBuffer + route * 0x2850 + slot * 0x158 + 0x60
```

| Address | Role |
| --- | --- |
| `0x1405EA0` | Writes a generated route Pokemon wrapper. |
| `0x1405F50` | Reads a generated route Pokemon wrapper. |
| `0x14060C0` | Reads and validates a generated route wrapper. |
| `0x1407230` | Refreshes or marks a generated route slot. |
| `0x13AF910` | Broad generated route audit and reconciliation pass. |
| `0x134C6D0` | Reads generated route wrappers, inserts selected entries into a route manager, then refreshes route slots. |

Route indices are bounded to `< 0x20`; slot indices are bounded to `< 0x1E`.

### Selected Pokemon Projection

| Address | Role |
| --- | --- |
| `0x1026D90` | Selected object setter. Reads the generated route buffer from the DA route manager, uses route/slot coordinates, copies the generated route wrapper, updates selected metadata, then stores the selected wrapper at `event+0x3A0`. |
| `0x10B9FE0` | Projects the selected wrapper into `owner+0xB8`, inside the `0x160` SelectPokemon body. |
| `0x10BAD90` | Sends the `owner+0xB0` SelectPokemon body. This is too late to be the only repair point. |
| `0x1032240` and `0x1032540` | State 10 validators that consume selected route and session material. |

A future runtime hook at or just after `0x1026D90` is more promising than a late send hook because it sees the selected route/slot wrapper before the selected payload is projected. It still must keep command/session records coherent.

### Selected Command Bridge

| Address | Role |
| --- | --- |
| `0x10FFBE0` | Resolves selected IDs through the selected command manager. |
| `0x10FFEB0` | Installs selected command object families 1 through 5 for a selected ID. |
| `0x1124660` | Parses object 4's `0x10A` blob into selected manager route/hash records. |
| `0x1125440` | Object 4 parser. Requires multiple structured sections before publishing records. |
| `0x10250F0` | Launch object builder. Resolves selected IDs, copies owner route/hash material, and serializes object 2 into launch slots. |
| `0x11AEDC0` | SHA-256 and RSA style verifier used for signed selected command payload material. |

Object 2 and object 4 are especially important:

- Object 2 stores a raw `0x110` payload used by launch and battle state.
- Object 4 stores a raw `0x10A` payload used to rebuild selected manager route/hash records.

That split explains why patching one visible Pokemon surface can still fail. The selected Pokemon wrapper, command object 1 identity bundle, object 2 launch blob, object 4 route/hash blob, selected manager records, and launch owner projections all need to agree.

## What Failed And What It Proved

Several candidate approaches were tested during development:

| Candidate | Result | Lesson |
| --- | --- | --- |
| Loose table edit only | Could reach save/transition but fail Adventure launch | The loose table is not the only source of truth. |
| Loose table plus `exefs/main` mirror updates | Changed the failure mode but still returned to lobby or crashed later | ExeFS mirrors matter, but they are not sufficient. |
| Validator/branch bypass candidates | Avoided some early failures but failed downstream | Bypassing checks leaves later launch/save/session code with incoherent state. |
| Late selected payload send focus | Useful as a diagnostic mirror, not a full fix | `0x10BAD90` happens after route buffer and command/session state already exist. |

The safest interpretation is that DA identity editing is blocked by runtime coherence, not by one missing branch patch.

## Emulator And BCAT Notes

The DA flow requests `gpoke` through the game's sync delivery path. In emulator testing, this matters because a BCAT sync can appear successful even if no real delivery payload was downloaded or populated.

An Eden source review found:

- The default BCAT backend is a null backend, so sync requests can finish successfully without fetching payloads.
- Upstream cache service code has issues around directory state, file name validation, and root directory enumeration unless patched in the emulator build.
- This does not make Eden the whole cause of the DA issue. It only means emulator BCAT behavior is a factor to keep in mind when reproducing `gpoke` or selected command behavior.

No editable loose `gpoke` command payload has been identified as a normal RomFS table. Static resource files can resemble payloads because they are dense binary data, but they should not be treated as command payloads unless a live runtime capture matches them.

## Current Safety Rules

- Do not expose species, form, Gigantamax, ability, moves, ball, version, shiny, capture flag, story gate, or OT gender as editable fields yet.
- Do not ship a DA identity patch that only bypasses validators.
- Do not treat a successful save prompt as proof that the Adventure launch path is safe.
- Keep ExeFS writes out of scalar DA edits unless an identity field is enabled again later.
- If identity editing returns, it must update all required runtime surfaces together.

## What Would Make Identity Editing Safe

There are three plausible paths:

| Path | What it would require | Risk |
| --- | --- | --- |
| Generation time hook | Hook the real row to wrapper generation path and rebuild selected route and session state from the edited row. | Promising, but must still align selected command objects and route/hash records. |
| Post parse selected command hook | Rewrite all five selected command object families after signed payload verification, then rerun or reproduce the object 4 route/hash bridge. | Powerful, but needs a larger runtime hook design. |
| Existing runtime swap mode | Swap only among identities already present in the active runtime cache and copy the matching records. | Narrower, but avoids inventing signed command records. |

The current best diagnostic target is the selected object path around `0x1026D90` and `0x1405F50`, paired with selected command object 2 and object 4 capture. That should show whether vanilla keeps the generated route wrapper, selected command records, route/hash records, and launch projections aligned for the same selected IDs.

## Planned Return Criteria

Before broader DA identity controls return, KM Editor needs evidence that it can do all of the following:

- Start an Adventure after replacing supported Pokemon identity fields.
- Preserve or rebuild the generated route buffer for the active route and slot.
- Preserve or rebuild selected command object families 1 through 5 for the selected ID.
- Keep object 2 launch blobs and object 4 route/hash blobs in sync.
- Keep selected manager route/hash records in sync with launch owner projections.
- Avoid validator bypasses that leave downstream save or lobby transition code inconsistent.
- Restore vanilla DA output without deleting unrelated LayeredFS files.
- Keep any future ExeFS regions separate from [[Hook Architecture]] owners such as Catch Cap, IV Screen, Royal Candy, Gym Uniform Removal, and Bag Hook.

Until those criteria are met, DA stays focused on scalar fields. That is less flashy than a full Pokemon swapper, but it keeps the editor from producing output that looks good in a table and misbehaves in the Max Lair.
