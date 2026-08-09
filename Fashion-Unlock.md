# Fashion Unlock

The unprefixed Fashion Unlock page covers Sword and Shield. It makes verified runtime ownership checks report clothing as unlocked while the output is active. Scarlet and Violet uses [[Fashion Unlock|Scarlet-and-Violet-Fashion-Unlock]].

## Before You Start

Validate matching Sword or Shield Base ExeFS and a writable Output Root. This is runtime output; it does not import or rewrite fashion ownership in the save.

## How To Use It

1. Open **Advanced Editors > Fashion Unlock**.
2. Stage Install, review the plan, and apply it.
3. Use Stage Uninstall to restore the owned checks.

No gender choice is required. The patch affects ownership checks after the active save is loaded.

## Example

With the patch installed, a fashion screen can treat an item as owned even when the active save does not contain the corresponding ownership state. After uninstall, the same save returns to its stored ownership state because no save block was changed.

## Technical Details

The two executable stubs replace the result of verified ownership getters. They do not enumerate fashion records or add inventory entries:

```mermaid
flowchart LR
    A["Fashion UI asks whether an item is owned"] --> B["Patched ownership getter"]
    B --> C["Unlocked result while output is active"]
    D["Save ownership data"] -.->|not rewritten| B
```

Each getter replacement is eight bytes and has the same two-instruction shape:

```text
mov w0, #1
ret
```

| Game | Direct getter | Mapped getter |
| --- | ---: | ---: |
| Sword 1.3.2 | `main.text+0x0143A2B0` | `main.text+0x0143A300` |
| Shield 1.3.2 | `main.text+0x0143A2E0` | `main.text+0x0143A330` |

Both sites must be vanilla or both must match the known return-true stub. A mixed pair is a conflict because the feature could otherwise report different ownership results through different call paths.

## Output And Safety

Fashion Unlock writes two small owned getter stubs in `exefs/main`. It does not change trainer model, gender, money, inventory, RomFS data, or save blocks. Removing the output returns the game to the ownership state stored in the save.

Other supported executable owners are preserved during install and uninstall.

## Common Problems Or Limits

- **Fashion is still locked:** confirm the generated executable is loading.
- **Staging is blocked:** the selected game does not match the build, or another mod changed an owned getter.
- **Ownership disappears after uninstall:** expected; the save itself was never modified.

Related: [[Hook Architecture]], [[Gym Uniform Removal]], [[Sword and Shield Troubleshooting]]
