# ExeFS Patches

This page is kept for older links. The old generic ExeFS Patch Manager surface has been replaced in the normal navigation by dedicated hook-aware editors.

Use these pages instead:

- [[Hook Architecture]] for the shared reserved-region model.
- [[Bag Hook]] for the shared startup item AMX hook.
- [[Catch Cap Editor]] for badge-level catch cap ExeFS edits.
- [[Royal Candy]] for Royal Candy ExeFS and Bag Hook slot 1 behavior.
- [[Starting Items]] for Bag Hook slots 2-20.

## Why The Generic Page Was Retired From Navigation

Executable patching is safest when each feature owns a documented region and has a feature-specific install and uninstall flow. The current hook editors do that:

- Catch Cap restores only Catch Cap-owned bytes.
- Royal Candy restores only Royal Candy-owned bytes.
- Bag Hook owns the AMX grant route and cascades dependent cleanup.
- Starting Items only writes Bag Hook slot payload.

The generic ExeFS concept still exists technically, but the user-facing workflow now favors named editors with explicit ownership and dependency rules.
