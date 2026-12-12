# Legends Z-A Trainers Editor

Trainers Editor changes mapped trainer settings and parties of up to six Pokemon. The trainer row owns battle-wide settings, while each occupied party slot owns its Pokemon instance values.

## Typical Workflow

1. Open **Trainers**. In the selected category, search by trainer name, a pokemon in the trainer’s party, or exact numeric trainer ID, then select a trainer.
2. Choose **Start Editing**.
3. Edit trainer-wide fields or select a party slot and edit its Pokemon.
4. Continue drafting other trainers or slots as needed, choose **Stage Trainer Changes** once, then review and apply the pending fields in **Changes**.
5. Reopen the trainer to confirm the effective party and projected stats.

**Details** shows the selected record's **Trainer ID**. Use that same number in the trainer search.

Drag the divider below the trainer table to change its height. You can also focus the divider and use the Up and Down arrow keys.

## What You Can Edit

Trainer fields:

* rank and Base prize money rate;
* AI flags;
* Mega Evolution and Last hand flags.

Party fields:

* species, form, level, and held item;
* four moves;
* gender, ability mode, nature, EVs, IVs, and shiny state.

Species choices come from Pokemon marked present in Z-A Pokemon Data.

AI controls expose **Basic**, **Strong**, **Expert**, and **Change**, preserving other stored flags. **Enable Change for All** includes loaded trainers hidden by filters. Confirm the group action, then review and stage its changes before output.

A move assignment of zero appears as **Not specified**. This is the stored assignment, not a prediction of the moves the game will choose in battle. Explicit move IDs and zero values keep their existing storage meaning.

EVs accept 0 through 252 per stat and no more than 510 across all six stats. IVs accept `-1` for random or default behavior, or 0 through 31 for a fixed value. The editor shows live EV and IV totals from the current draft. Invalid individual values and an EV total above 510 remain visible for correction but cannot be copied, staged, reviewed, or applied.

Base prize money shows the payout calculated from the highest projected party level. Drafted level changes, cleared slots, and pasted party drafts update the preview immediately. KM Editor writes only the stored unsigned rate; player bonuses and separate scripted rewards are outside this field.

Party slots can copy and paste a complete editable draft. A paste into an empty slot shows the drafted species, form, sprite, label, and level before staging, and marks the slot as a Draft. The copied member remains reusable for compatible destinations. Pasting stays local until **Stage Trainer Changes** is chosen.

Fill new slots consecutively. A valid draft in the preceding slot permits the next paste without an intervening Stage, but an empty or invalid gap blocks it. For example, copy slot 1, paste into slots 2 and 3, change their levels or moves, and stage once. An empty species-zero slot has no Pokemon artwork and is not an Egg.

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

Trainers and Trainer Pools resolve display names and class labels through the active project text and trainer identity rules. Use the ID, Class, and Battle columns to distinguish records that share a name. For example, Corbeau has distinct ally parties for the story (2912), endgame (2946), and DLC (2836). Select the entry for the battle you want to edit.

**Edit name text** and **Edit class text** open the exact localized Text entry when one exists. Hyperspace trainers open their archetype text instead. A warning shows how many trainers share the same entry because editing shared text changes every user of that entry. Generated names without a dedicated message row remain unavailable.

The **Battle class pair** selector can stage another verified existing pair for supported trainers. It updates the exact two stored class fields through the normal Changes session. Hyperspace archetypes and unresolved pairs cannot use this reassignment. Class-pair storage is verified, but this action does not promise a matching model, intro, throw, loss animation, camera, or music change. Appearance and model replacement remain unavailable.

Projected HP, Attack, Defense, Special Attack, Special Defense, and Speed update as party fields change. EV, IV, and Base prize money summaries use the same projected party. These values are a team building preview, not extra fields written to the trainer record.

**Stage Trainer Changes** submits mapped trainer and party drafts retained across trainers in one ordered batch. A failed Stage preserves those drafts, while success clears only the exact submitted values. **MAX IV** and the dedicated trainer identity actions keep their separate scope.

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

## Trainer Pools

Trainer Pools is a separate workflow for fixed-count swaps across verified Story and Infinity pool mirrors. Pool entries use the same readable trainer names shown by Trainers. The labels follow the active localized project text, but the stored trainer identity still determines every mirrored reference changed by a swap.

The workflow swaps two compatible trainer identities without moving or rewriting their Trainer party records. Pool size, positions, weights, tags, conditions, appearance IDs, AI data, and unknown fields are preserved. Only one dedicated pool swap can be staged at a time.

See also: [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Moves Editor|Legends-Z-A-Moves-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
