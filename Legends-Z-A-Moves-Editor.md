# Legends Z-A Moves Editor

Moves Editor edits the Z-A runtime battle and timing records with names from the active project's text resources. The list projects the Normal Move values when present and shows Cooldown instead of PP.

## Typical Workflow

1. Open **Moves**, search by move name, ID, Pokemon owner, or the exact `boss` filter, and select a move.
2. Choose the **Normal Move**, **Plus Move**, or **Boss Move** runtime variant.
3. If the variant has more than one timing profile or repeated row, select the exact **Timing Profile** and **Timing Row**.
4. Choose **Start Editing**, change the intended fields, and stage the move draft.
5. Review every battle, timing, and player-damage owner in **Changes** before applying.

## Filter moves

Choose **Filter** beside the session controls and select **Apply** in the dialog. Type, category, power, accuracy, cooldown in seconds, and flags follow the variant shown in the list. You can find moves with a boss variant while viewing regular moves. **Show only available moves** requires `canUseMove` and a move ID above zero. Filtering preserves unsaved changes.

## Effect Time

Effect Time is a duration in seconds for effects that consume that field, separate from cooldown. The editor accepts 0 through 45. Normal and Plus variants can differ: Swords Dance uses 20 and 23 seconds, Growl 12 and 15, and Light Screen and Reflect 35 for both in the original data.

It is not a universal status timer. Thunder Wave and Protect can have zero in this field while timed behavior is controlled elsewhere, so zero must not be read as infinite duration.

## What You Can Edit

Runtime battle controls cover:

* type, damage class, power, and critical rank for each stored variant;
* HP recovery, recoil, drain, conditions, condition chance, count, and duration;
* stat changes and verified battle flags;
* shared accuracy and cooldown.

Advanced groups cover:

* charge, animation, and motion behavior;
* spawn origin, locator, offsets, and direction;
* targeting, range, and height tolerance;
* projectile counts, correction, and replacement pairs;
* effect timing and advanced battle behavior.

Numeric inputs are bounded to verified game storage and behavior ranges, while enum-like fields use closed choices. Runtime power accepts 0 through 255, accuracy accepts 0 through 100 percent, and cooldown accepts 0 through 60 seconds in 0.1-second steps. Projectile selectors use IDs found in the active project. Minimum and maximum pairs must remain ordered, and each projectile replacement requires both an original and a replacement value.

The selected row also shows source and layer information. Unsupported values remain preserved, and unsafe shapes fail closed instead of being rebuilt.

Under **Runtime Stat Changes**, **Target** shows who receives the stat changes for the selected runtime variant. **Hit target(s)** and **User** set a common recipient and change that variant's effect behavior. An existing effect can instead show its move target or appear as **Effect-defined or scripted**.

## Runtime Variants And Timing

Normal Move, Plus Move, and Boss Move keep separate battle and timing data. Boss Move is used by Rogue Mega moves and equivalent scripted boss attacks. Selecting a runtime variant shows only the timing profiles that belong to that variant.

| Runtime variant | Stored battle variant | Purpose |
| --- | ---: | --- |
| Normal Move | `0` | Ordinary runtime battle behavior. |
| Plus Move | `1` | Plus-specific runtime battle behavior. |
| Boss Move | `2` | Scripted-boss runtime battle behavior. |

The selected variant is authoritative. If a Plus or Boss row is missing, the inspector reports that absence rather than borrowing Normal values.

A runtime variant can contain more than one independent timing profile. When **Timing Profile** appears, its raw timing move ID identifies the exact profile stored by the game. **Timing Row** selects a repeated row inside that profile by its occurrence. Accuracy and cooldown apply to every occurrence in the selected profile only. Editing one variant, profile, or occurrence does not silently replace another. Duplicate physical rows remain separate and preserve their original order.

Hydro Pump is a useful example of why profile identity matters. Its timing family includes raw IDs `56`, `1056`, `2056`, and `3056`. Editing Plus profile `1056` stays isolated from Normal `56` and the Boss profiles `2056` and `3056`. If a selected profile contains repeated physical rows, occurrence 1 and occurrence 2 remain separately addressable for occurrence-owned fields.

```mermaid
flowchart TD
    A["Selected base move"] --> B["Normal battle variant 0"]
    A --> C["Plus battle variant 1"]
    A --> D["Boss battle variant 2"]
    B --> E["Normal timing profiles and occurrences"]
    C --> F["Plus timing profiles and occurrences"]
    D --> G["Boss timing profiles and occurrences"]
    D --> H["Verified player-damage Attack IDs"]
    I["Scripted boss selectors"] -.->|Verified owners| D
```

## Boss Player Damage

Boss Move power and damage to the player are different systems. Power belongs to the Boss battle variant and affects the move's Pokemon-facing battle calculation. **Boss Player Damage** is stored per exact Attack ID and represents raw player HP damage when that Attack row's hitbox connects.

Each verified player-damage value accepts an integer from 0 through 999. A move can own several Attack IDs, and each remains independent. Changing Attack ID 852, for example, does not flatten or overwrite a sibling Attack ID on the same move.

The technical descriptor under each control lists its owning Attack ID and active bullet consumers. A row remains visible but cannot be edited if no active consumer invokes it or if the active and verified base shapes disagree. This prevents a plausible-looking number from being written to an Attack row that no longer has the verified gameplay link.

### Controller Schedule Versus Timeline Condition

Two independent conditions can govern one damage row:

```mermaid
flowchart LR
    A["Boss controller action slot"] --> B["Owner-specific Battle Stage and HP Phase schedule"]
    B --> C["Effect timeline is reached"]
    C --> D["Exact Shoot action local condition"]
    D --> E["Bullet invokes one Attack ID"]
    E --> F["Raw player HP damage"]
```

The controller schedule says where one boss can choose that action slot. The effect timeline then decides whether each exact Shoot step launches. **Runs when reached** means that Shoot step has no local condition; it does not mean the whole move is globally active. **Before HP Phase 2 transition completes** and **After HP Phase 2 transition completes** are local transition checks. Other readable badges describe controller patterns, boss/species/form identity, or choreography. Raw condition tags remain secondary technical detail rather than the user-facing schedule.

Outrage shows why these scopes must stay separate. Dragonite can schedule its Outrage slot in both HP Phases, Tyranitar only in HP Phase 2, and Rayquaza in both full-health Battle Stages. Attack ID 2110 contributes 60 player damage through two distinct Runs-when-reached launches; Attack ID 2784 contributes 80 through one. The alternate timeline contains both components, so they are not phase-based power alternatives, and the exact owner that selects that alternate timeline is not claimed.

Some verified Attack rows have an active BulletParam consumer but no reachable exact Shoot action. Those rows keep their controller schedule where known and state the no-timeline boundary instead of inventing a local phase condition.

## Adjust where a boss move hits

Open **Effects** and check the launch frames and conditions for each bullet. Adjust the supported radius, height, lifetime, launch position, or scale. A larger radius increases coverage. Moving the launch forward can leave a gap close to the boss. The visible effect and the controller's decision to attack can stay the same.

For example, assign the boss version of Brutal Swing to Tyranitar in **Boss Actions**. In Moves, select Brutal Swing and choose Tyranitar under **Additional boss species**. The extra launch covers all forms of one species and preserves Darkrai's original launches. **Original only** removes the extra launch. A mismatched species condition can produce an animation with no hit.

**Boss Actions** can also include normal moves with matching battle and timing data. This option is experimental. The regular and boss versions are separate choices, even with the same name. Turning the option off keeps the current selection.

A shared bullet affects all moves using it. Review those moves together. Conflicting edits to the same value block output. For standalone output, each edited timeline gets a small `.trpak`. KM Editor redirects its entry in `arc/data.trpfd` and leaves other files in their original packs. Restoring the original timeline removes its project-owned pack while preserving other edits.

## Scripted Boss Owners

When Boss Move is selected, the owner panel shows verified scripted-boss controller profiles that currently reference the move through writable selector data. This is a reverse link for context; selecting Boss Move does not by itself prove that a particular controller uses it.

Controller slots can be shared. Editing a selector from [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] changes the target for every verified profile that owns that selector cell. The Moves editor then reports the effective owners after the workflow reloads. Controller membership, action order, phase or form scheduling, and choreography remain outside the move record.

### Boss Hit Behavior

In **Boss Move**, expand **Boss hit behavior** for Blizzard, Solar Beam, Water Pulse, Dark Pulse, or Power Whip. The notes describe the original scripted attacks in game version 2.0.2. They explain how hitbox duration, repeat intervals, and contact affect hit counts. For example, Rogue Mega Froslass's Blizzard lasts seven seconds after the icicles appear and can hit again each second. **Boss Player Damage** still controls damage to the player per connected hitbox.

## Revert A Selected Move To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage every verified battle variant, timing profile, and timing occurrence for the selected move from clean base data. The restoration includes mapped read-only values and preserves duplicate physical rows instead of reducing them to one logical record.

The action uses the normal Review and Apply workflow and never writes output directly. Finish or discard a local draft for the selected move first. Unrelated pending edits remain staged, and a move that cannot be matched safely to exact verified base rows is blocked with a diagnostic.

Complete restoration preserves every verified battle variant, raw timing profile, duplicate occurrence, and Boss Player Damage row associated with the selected move. It does not collapse duplicate rows into one logical record or restore unrelated moves.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Trainers Editor|Legends-Z-A-Trainers-Editor]], [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
