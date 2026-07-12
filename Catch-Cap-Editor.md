# Catch Cap Editor

Catch Cap changes Sword and Shield's badge-based wild-capture level limits. It patches both the Trainer Card display and the real runtime capture gate.

## Before You Start

Validate clean Base ExeFS for the selected game and a writable Output Root. Sword and Shield use different executable layouts, so KM Editor chooses the patch only after confirming the build.

## How To Use It

1. Open **Advanced Editors > Catch Cap**.
2. Set the cap for badge counts 0 through 7.
3. Stage the change, review the plan, and apply it.

Eight badges remain fixed at level 100. Obedience is a different rule and is not changed here.

## Output And Safety

Catch Cap writes only its reserved ranges in `exefs/main`. It can be installed, changed, or removed during a playthrough because it does not grant items or write save data.

Uninstall restores only Catch Cap-owned bytes. Other supported features in the same generated executable are preserved; if no owned changes remain, KM Editor can remove the generated file and fall back to base.

## Common Problems Or Limits

- **The card changed but catching did not:** old display-only output needs to be restaged with the current editor.
- **Staging is blocked or foreign:** another mod owns the hook site, or the executable is unsupported.
- **High-level Pokemon still disobey:** obedience is outside Catch Cap.

Related: [[Hook Architecture]], [[IV Screen]], [[Royal Candy]], [[Sword and Shield Troubleshooting]]
