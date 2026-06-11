# ExeFS Patches

This page is kept for older links. The old generic ExeFS Patch Manager surface has been replaced in the normal navigation by dedicated hook-aware editors.

Use these pages instead:

- [[Hook Architecture]] for the shared reserved-region model.
- [[Bag Hook]] for the shared startup item AMX hook.
- [[Catch Cap Editor]] for the disabled work-in-progress badge-level catch cap experiment.
- [[Royal Candy]] for Royal Candy ExeFS and Bag Hook slot 1 behavior.
- [[Starting Items]] for Bag Hook slots 2-20.

## Why The Generic Page Was Retired From Navigation

Executable patching is safest when each feature owns a documented region and has a feature-specific install and uninstall flow. The supported release hook editors do that:

- Royal Candy restores only Royal Candy-owned bytes.
- Bag Hook owns the AMX grant route and cascades dependent cleanup.
- Starting Items only writes Bag Hook slot payload.

Catch Cap is documented as a disabled WIP because in-game testing showed that the trainer-card catch-cap message can diverge from actual wild-capture behavior. It is hidden from the release UI until the real gameplay path is understood.

The generic ExeFS concept still exists technically, but the user-facing workflow now favors named editors with explicit ownership and dependency rules.
