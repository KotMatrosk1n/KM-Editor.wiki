# NPC Item Gift

NPC Item Gift changes confirmed fixed item and quantity grants in mapped Sword and Shield event scripts. It is for known script calls, not every reward system in the game.

## Before You Start

Validate a writable Sword or Shield project. Confirm the NPC, gift instance, version label, and source script before editing.

## How To Use It

1. Open **Advanced Editors > NPC Item Gift**.
2. Choose an NPC or reward group.
3. Edit the item and quantity for its mapped gift instances.
4. Stage that NPC, review its dedicated plan, and apply it before switching to another NPC.

Use **Restore NPC Default** to return a mapped gift to its known vanilla item and amount.

## Important Behavior

KM Editor patches only confirmed item, quantity, and required companion cells around known item-grant calls. It does not rebuild the whole AMX script.

The item picker excludes `None`, placeholders, unusable entries, and reserved Royal Candy ownership. Version-exclusive leaders are shown only on the appropriate game route. Leon's starter-based held-item reward is treated as one mapped reward with multiple item choices, not three unrelated gifts.

## Output And Safety

Only one NPC or reward group can be staged at a time. Nearby unrelated script cells remain unchanged. Restoring a gift also touches only its owned cells.

The raw Trainer `Gift` field is not the source of these fixed rewards.

## Common Problems Or Limits

- **A reward is not listed:** dynamic, table-driven, facility, daily, clothing, card, bike, heal, Pokemon, or story-state rewards need separate decoded workflows.
- **The NPC gives the old item:** confirm the correct script and Output Root are loading.
- **Staging is blocked:** the mapped cells no longer match a supported script shape.

Related: [[Trainers Editor]], [[Bag Hook]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
