# Placement Editor

This Legends Z-A page covers data backed spawner placement transforms.

It focuses on Z-A object and Pokemon spawner records that KM Editor can load from data tables. It is not a freeform scene editor.

## What It Shows

* Placement object list grouped by readable district, sector, dungeon, Wild Zone, event, and generated fallback labels where known.
* Source file and archive member provenance.
* Object category and spawner context.
* Position, rotation, and attach transform values.
* Pokemon spawner context where the selected record points at Pokemon source data.
* Item ball spawner context and item names where generated item ball data is available.

```mermaid
flowchart LR
    A["Spawner table"] --> B["Placement object"]
    B --> C["Position"]
    B --> D["Rotation"]
    B --> E["Attach transform"]
```

## What You Can Edit

* Position values.
* Rotation values.
* Attach transform values.

## What It Does Not Edit

Placement focuses on mapped data backed spawner transforms. Pokemon spawner groups expose the underlying transform rows for movement edits, and item ball groups use generated item ball context when available. Wild encounter slot edits live in [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]], fixed Pokemon edits live in [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]], and freeform scene editing is outside this page.

## Save Behavior

Saving a placement object stages only mapped transform fields into the active session. Source provenance stays visible so you can tell which spawner table owns the row before apply.

## When To Use This

* Moving supported Z-A spawner placements.
* Finding repeated Pokemon or item ball spawners by readable area instead of raw object IDs.
* Reviewing where a spawner record comes from.
* Editing placement transforms without touching unrelated object data.

## Notes

Only mapped data backed spawner records are editable. Other scene content is outside this editor.
