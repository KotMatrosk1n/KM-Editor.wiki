# Hyper Training

Hyper Training changes the minimum level required to use Hyper Training in Sword and Shield.

## Before You Start

Validate matching Sword or Shield Base ExeFS and Base RomFS data plus a writable Output Root. The workflow updates executable logic, event script behavior, and supported dialogue together.

## How To Use It

1. Open **Advanced Editors > Hyper Training**.
2. Choose a minimum level from 1 through 100.
3. Stage the change, review the plan, and apply it.

Use **Restore Vanilla** to put the supported cutoff and related output back to their base behavior.

## Output And Safety

KM Editor writes the confirmed cutoff in `exefs/main`, including the preflight, eligible-slot, and gray-out picker checks, plus the matching event-script and English dialogue changes.

Executable output is limited to Hyper Training-owned ranges and preserves Catch Cap, IV Screen, Royal Candy, and other supported owners.

## Common Problems Or Limits

- **The NPC still refuses:** confirm every planned file was written and the event-script output is loading.
- **The picker still rejects or grays out an eligible Pokemon:** the executable checks and script output are out of sync. Reapply the current cutoff and confirm the active mod uses the same Output Root.
- **Dialogue in another language still shows the vanilla level:** only the English dialogue entry is updated. The gameplay checks still use the selected cutoff.
- **Staging is blocked:** the selected executable is unsupported or an owned range was changed by another mod.

Related: [[Hook Architecture]], [[IV Screen]], [[Sword and Shield Troubleshooting]]
