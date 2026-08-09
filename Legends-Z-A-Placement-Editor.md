# Legends Z-A Placement Editor

Placement Editor moves or rotates supported Pokemon and item-ball spawners. It groups records by readable game context while keeping the exact source owner visible.

## Typical Workflow

1. Open **Placement** and choose a Pokemon Spawner or Item Ball Spawner group.
2. Select the exact row and review its current transform and source state.
3. Choose **Start Editing**, change only the needed transform values, and stage the draft.
4. Open **Changes**, review the target, and apply it in the output layout used by your project.

A simple edit can change only Position X while preserving Position Y, Position Z, all three rotations, and the attach-transform setting.

## Categories

* **Pokemon Spawners** groups supported Pokemon placement records by area, phase, variant, event, or other resolved context.
* **Item Ball Spawners** groups supported item ball placement records by their resolved context.

The groups and tabs are navigation aids; staging still targets the exact underlying spawner row.

Numbered Wild Zones use one stable **Spawner N** order across Placement and Wild Encounters. Wild Zones and their numbered spawners sort naturally, while transform-only rows keep a descriptive fallback instead of receiving a guessed number.

## What You Can Edit

* position X, Y, and Z;
* rotation pitch, yaw, and roll;
* whether the attach transform is enabled.

Staging adds only those mapped transform fields. Changing a placement does not change Pokemon encounter data, item identity, or arbitrary scene objects. Use [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] for Pokemon data.

Only mapped, data backed spawners appear as editable. A record that exists only in unrelated scene or script data is outside this editor.

## How Placement Ownership Works

The friendly group and tab are navigation labels. The staged target remains the exact underlying spawner record and its transform fields.

```mermaid
flowchart LR
    A["Readable area or event group"] --> B["Exact spawner row"]
    B --> C["Position X, Y, Z"]
    B --> D["Pitch, yaw, roll"]
    B --> E["Attach transform enabled"]
    C --> F["Reviewed Placement change"]
    D --> F
    E --> F
    B -.->|Reference only| G["Encounter Pokemon or item identity"]
```

This separation matters when one Pokemon encounter is linked from more than one placement. Moving the selected placement changes that spawner's transform; editing the shared Pokemon row in Wild Encounters can affect every placement that references the row.

## Limits And Safe Use

KM Editor does not add arbitrary scene objects or expose transform rows whose storage cannot be mapped safely. Keep position and rotation edits small at first, apply one reviewed group, then reopen Placement to confirm the effective values before combining larger changes.

See also: [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
