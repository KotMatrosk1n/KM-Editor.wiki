# Profanity Filter

Profanity Filter is a Sword and Shield tool that disables the naming profanity check for player and Pokemon names.

## Before You Start

Validate matching Sword or Shield Base ExeFS and a writable Output Root. The tool supports verified 1.3.2 builds and blocks unknown executable layouts.

## How To Use It

1. Open **Tools > Profanity Filter**.
2. Review the detected status.
3. Choose **Install** or **Uninstall**.
4. Refresh the tool to confirm the result.

## Output And Safety

The tool patches one owned call-result instruction in `exefs/main`. Uninstall restores those four bytes from base. Other supported executable features are preserved, and the generated file is removed only when it is otherwise identical to base.

## Common Problems Or Limits

- **Status is blocked:** the selected build is unsupported or another mod changed the same call site.
- **The check still appears:** confirm the newest Output Root executable is loading.
- **Other naming rules remain:** this tool changes the profanity check, not every possible length, character, or UI restriction.

Related: [[Hook Architecture]], [[60FPS Patch]], [[Sword and Shield Troubleshooting]]
