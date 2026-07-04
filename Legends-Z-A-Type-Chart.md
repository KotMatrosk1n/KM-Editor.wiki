# Type Chart

This Legends Z-A page covers the type effectiveness table in `exefs/main`.

Unlike most Z-A editors, Type Chart is an ExeFS backed advanced editor. It uses its own review and apply flow because it patches a verified executable table.

## What It Shows

* The 18 by 18 type effectiveness table.
* Current effectiveness values for attacker and defender type pairs.
* Diagnostics when the selected `exefs/main` build is not recognized.
* Review and apply state inside the Type Chart page.

```mermaid
flowchart LR
    A["Load exefs/main"] --> B["Find verified table"]
    B --> C["Edit cells"]
    C --> D["Review patch"]
    D --> E["Apply exefs/main output"]
```

## What You Can Edit

* Individual type effectiveness cells.
* Restore the verified base table where supported by the editor action.

## What It Writes

Type Chart writes a generated `exefs/main` with only the verified type table bytes changed. The base ExeFS file is not modified, and the tool keeps review and apply inside the Type Chart page.

## Output

Type Chart writes executable output from its own page. It does not use the normal Changes page output mode picker.

## When To Use This

* Changing Z-A type matchups.
* Restoring the verified base table after testing changes.

## Notes

The editor supports verified Z-A `exefs/main` builds only. If the build ID is unknown, KM Editor reports diagnostics and will not patch the file.
