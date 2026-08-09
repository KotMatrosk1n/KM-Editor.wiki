# Legends Z-A Trainers Editor

Trainers Editor changes mapped trainer settings and parties of up to six Pokemon. The trainer row owns battle-wide settings, while each occupied party slot owns its Pokemon instance values.

## Typical Workflow

1. Open **Trainers**, search by name, class, or stable record context, and select a trainer.
2. Choose **Start Editing**.
3. Edit trainer-wide fields or select a party slot and edit its Pokemon.
4. Save the local draft, review the pending Trainer fields in **Changes**, and apply them.
5. Reopen the trainer to confirm the effective party and projected stats.

## What You Can Edit

Trainer fields:

* rank and money rate;
* AI flags;
* Mega Evolution and Last hand flags.

Party fields:

* species, form, level, and held item;
* four moves;
* gender, ability mode, nature, EVs, IVs, and shiny state.

Species choices come from Pokemon marked present in Z-A Pokemon Data.

**MAX IV** stages all six IVs at 31 for every occupied party slot on the selected trainer. Empty slots are skipped, and IVs already at 31 do not create extra pending fields.

```mermaid
flowchart TD
    A["Selected trainer row"] --> B["Rank, money rate, AI, battle flags"]
    A --> C["Party slot 1"]
    A --> D["Party slots 2 through 6"]
    E["MAX IV"] --> C
    E --> D
    C --> F["Only non-31 IV fields are staged"]
    D --> F
```

This is a batch convenience, not a separate stat system. It creates ordinary slot-level IV changes for the selected trainer only.

## Names, Classes, And Stat Previews

Names and classes prefer localized text from the active project, with stable record context used when useful text is unavailable. Hyperspace trainer names stay numbered so similar rows remain distinguishable; their Class column uses the matching localized character classification when present and a generic fallback otherwise.

Projected HP, Attack, Defense, Special Attack, Special Defense, and Speed update as party fields change. These values are a team building preview, not extra fields written to the trainer record.

Staging records mapped trainer and party changes in the normal Changes session. Search includes stable record context, so localized or broadly named rows remain findable.

## Shared Urbain And Taunie Rosters

Some internal party rows are shared by Urbain and Taunie. The starter suffix selects the starter branch, while the player's saved appearance selects which rival is active. Editing one of these rows therefore affects either rival whenever the game selects that shared row.

Meowstic adds a second runtime rule. With **Trainer-dependent** gender, the active trainer actor selects the form: a male trainer uses male form 0 and a female trainer uses female form 1. On the shared rival rows, a male player faces Taunie and therefore gets female form 1; a female player faces Urbain and gets male form 0. The rule is independent of party slot.

```mermaid
flowchart TD
    A["Shared rival party row"] --> B{"Player appearance"}
    B -->|Male player| C["Taunie is active"]
    B -->|Female player| D["Urbain is active"]
    C --> E["Trainer-dependent Meowstic: female form 1"]
    D --> F["Trainer-dependent Meowstic: male form 0"]
    G["Starter suffix"] --> H["Chooses fire, grass, or water party branch"]
    H -.->|Does not choose the rival| B
```

Choosing explicit Male or Female disables the runtime choice. KM Editor then limits the stored form to the matching normal or Mega form and updates the paired draft. A direct mismatch is rejected instead of leaving an explicit gender with the wrong form.

In vanilla, shared-rival Meowstic first appears in the Mission 8 boss team at level 55 in slot 3 and moves to slot 1 in later teams. If you add Meowstic to an earlier shared row or another slot, Trainer-dependent behavior still follows the active rival.

## Names And Generated Trainers

Ordinary names and classes use localized project text when it can be resolved safely. Hyperspace trainer names remain numbered so generated rows stay distinguishable; their Class value uses the matching localized character classification when available. A broad fallback label means the row is editable but a more specific name or class was not proven.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Moves Editor|Legends-Z-A-Moves-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
