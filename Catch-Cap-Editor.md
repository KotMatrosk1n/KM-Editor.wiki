# Catch Cap Editor

Catch Cap changes Sword and Shield's badge-based wild-capture level limits. It patches both the Trainer Card display and the real runtime capture gate.

## Before You Start

Validate clean Base ExeFS for the selected game and a writable Output Root. Sword and Shield use different executable layouts, so KM Editor chooses the patch only after confirming the build.

## How To Use It

1. Open **Advanced Editors > Catch Cap**.
2. Set the cap for badge counts 0 through 7.
3. Stage the change, review the plan, and apply it.

Eight badges remain fixed at level 100. Obedience is a different rule and is not changed here.

The vanilla ladder is:

| Badges | Cap |
| ---: | ---: |
| 0 | 20 |
| 1 | 25 |
| 2 | 30 |
| 3 | 35 |
| 4 | 40 |
| 5 | 45 |
| 6 | 50 |
| 7 | 55 |
| 8 | 100 |

## Example

You can set the zero-badge cap to 20 and the one-badge cap to 30 while leaving the later badge values unchanged. The Trainer Card and the actual capture check will then use the same staged ladder. Catch Cap does not change obedience.

## Technical Model

The editor treats the values for badge counts 0 through 7 as one logical ladder, but the display and runtime checks live in separate owned executable ranges. A current plan updates both ranges together:

```mermaid
flowchart LR
    A["Eight editable cap values"] --> B["Trainer Card display range"]
    A --> C["Runtime capture-gate range"]
    B --> D["One consistent cap ladder"]
    C --> D
```

The stored table is a nine-byte payload. Each byte is one level cap from 1 through 100, and byte 8 is normalized to 100. The adjacent `CCHv1` marker identifies the current layout; the display hook, runtime gate, return paths, and fixed cave slots complete the owned feature state.

The primary per-game locations are:

| Game | Display hook | Cap table | Runtime capture gate |
| --- | ---: | ---: | ---: |
| Sword 1.3.2 | `main.text+0x013AE3AC` | `main.text+0x013AE3B0` | `main.text+0x013AE3DC` |
| Shield 1.3.2 | `main.text+0x013AE3DC` | `main.text+0x013AE3E0` | `main.text+0x013AE40C` |

Older display-only KM output is a recognized migration source. Staging the ladder again adds the runtime gate that consumes the same table. A branch at the hook site without the KM marker, or unknown bytes in the owned gate and cave regions, is foreign rather than a safe migration.

## Output And Safety

Catch Cap writes only its reserved ranges in `exefs/main`. It can be installed, changed, or removed during a playthrough because it does not grant items or write save data.

Uninstall restores only Catch Cap-owned bytes. Other supported features in the same generated executable are preserved; if no owned changes remain, KM Editor can remove the generated file and fall back to base.

## Common Problems Or Limits

- **The card changed but catching did not:** old display-only output needs to be restaged with the current editor.
- **Staging is blocked or foreign:** another mod owns the hook site, or the executable is unsupported.
- **High-level Pokemon still disobey:** obedience is outside Catch Cap.

## Independent Obedience Limits

[Obedience Level](Obedience-Level) separately edits the traded Pokemon limits for zero through eight badges. Its battle and display tables do not share Catch Cap's values or ownership.

Related: [[Hook Architecture]], [[IV Screen]], [[Royal Candy]], [[Sword and Shield Troubleshooting]]
