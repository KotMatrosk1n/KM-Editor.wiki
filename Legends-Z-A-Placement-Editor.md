# Placement Editor

This Legends Z-A page covers data backed spawner placement transforms.

It focuses on Z-A object and Pokemon spawner records that KM Editor can load from data tables. It is not a freeform scene editor.

## What It Shows

* Placement object list with readable object names where known.
* Source file and archive member provenance.
* Object category and spawner context.
* Position, rotation, and attach transform values.
* Pokemon spawner context where the selected record points at Pokemon source data.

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

## When To Use This

* Moving supported Z-A spawner placements.
* Reviewing where a spawner record comes from.
* Editing placement transforms without touching unrelated object data.

## Notes

Only mapped data backed spawner records are editable. Other scene content is outside this editor.
