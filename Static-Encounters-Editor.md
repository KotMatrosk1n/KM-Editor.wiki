# Static Encounters Editor

Static Encounters edits supported fixed, scripted, and overworld encounter records. The unprefixed page describes Sword and Shield; Scarlet and Violet has its own game-specific page.

## Before You Start

Validate a writable project and confirm the selected zero-based record index. Event scripts can add behavior outside the table itself.

## How To Use It

1. Open **Encounters & Pokemon Sources > Static Encounters**.
2. Search by index, species, form, or source.
3. Edit the enabled species, form, level, held item, ability, nature, gender, shiny-lock, scenario, Dynamax, Gigantamax, move, EV, or IV fields.
4. Stage and review the record in [[Changes and Apply]].

**Remove Static Shiny Lock** stages eligible shiny-rule changes after confirmation.

## Example

If Placement shows a `StaticObject` link to index 12, open zero-based Static Encounter record 12 before changing its species or level. The object can still be gated or adjusted by an event script, so a table change does not remove story conditions.

## Important Behavior

The displayed index matches the underlying zero-based Sword and Shield record position. [[Placement Editor]] uses that same index when it resolves `StaticObject` links.

```mermaid
flowchart LR
    A["Placement StaticObject link"] --> B["Zero-based static record index"]
    B --> C["Pokemon-instance fields"]
    D["Event script and progression"] --> E["Runtime encounter"]
    C --> E
```

The record supplies mapped Pokemon data while the surrounding script can supply when, where, or under which story state it is used.

## Data Ownership

Sword and Shield static records live in `romfs/bin/script_event_data/event_encount_data.bin`. The selected zero-based index is the record key used by the writer and by Placement cross-links. Staging patches that record's mapped fields and preserves the rest of the serialized entry.

Removing an eligible shiny lock changes the record's stored shiny rule. It does not scan event scripts for additional forced or blocked behavior.

## Output And Safety

Only mapped fields are editable. KM Editor preserves the rest of the record and refreshes retained Placement labels after related output is applied.

## Common Problems Or Limits

- **The encounter still follows old behavior:** its event script may impose additional rules.
- **The wrong encounter changed:** confirm the zero-based index and source.
- **A field is absent:** not every static encounter stores every Pokemon-instance value.

Related: [[Placement Editor]], [[Pokemon Editor]], [[Text Viewer]], [[Sword and Shield Troubleshooting]]
