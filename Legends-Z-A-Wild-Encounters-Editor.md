# Legends Z-A Wild Encounters Editor

Wild Encounters starts from spawner ownership, then groups existing Pokemon slots into readable locations and event contexts. Tabs inside each group identify the pool, point, phase, floor, rank, mission, chapter, or other source bucket that owns the row.

## Drafts And Batch Staging

Edit several records or slots before choosing **Stage Encounter Changes**. The action includes retained encounter drafts outside the current selection and submits shared fields once. Invalid or unavailable drafts prevent partial staging; correct them and try again. Successful staging clears only the submitted values and preserves newer input.

Copy and paste remain drafts until staged. Slot cards, species names, sprites, levels and probabilities reflect valid draft values immediately. Pasting into a focused slot uses that destination and preserves fields outside the clipboard selection. Field ownership remains specific to this game.

## Typical Workflow

1. Open **Wild Encounters** and choose the readable location or event group.
2. Select the spawner tab, then the exact Pokemon slot or boss row.
3. Review the linked placements and ownership summaries before editing.
4. Choose **Start Editing**, change the supported fields, and save the local draft.
5. Review every shared row, slot, spawner, selector, or partner target in **Changes** before applying.

Every selected Pokemon entry shows its placement table, including entries with only one linked placement. Each row identifies the exact spawner and slot and shows Weight, time, weather, phase conditions, Alpha chance, and map role when available.

The slot table keeps its headings visible while scrolling and moves above the selected slot fields in narrower windows. The details keep the shared pokemon record, spawner slot, and spawner population in separate groups. Staging shared pokemon fields updates every linked placement that points to the entry. Weight and Slot Max Count remain specific to the selected placement, while Overall Min Count and Overall Max Count belong to its spawner.

```mermaid
flowchart TD
    A["Readable group and tab"] --> B["Exact spawner"]
    B --> C["Selected placement slot"]
    C --> D["Shared Pokemon encounter row"]
    C --> E["Weight and Slot Max Count"]
    B --> F["Overall Min and Max Count"]
    D --> G["Species, traits, levels, Alpha, IVs, moves"]
    H["Primary boss controller lineage"] --> I["Shared action selector cells"]
    I --> J["Normal, Plus, or Boss runtime move target"]
```

This hierarchy explains the scope shown in the pending summary. Editing a shared Pokemon field can affect several placements. Editing Weight affects only the selected slot. Editing Overall Min Count affects the owning spawner and its mapped appearance objects. A shared boss selector can affect several controller profiles even though you opened it from one encounter.

## Organization

Supported context includes:

* numbered Wild Zones;
* districts, sectors, spawn groups, spawn points, special encounters, and alpha sources outside Wild Zones;
* rooftops;
* Dimension Wild type pools and ranks;
* Dimension and normal dungeons;
* boss battles and their phases, rematches, simulations, or rush variants;
* side missions, story chapters, and other events.

Raw source context remains visible when a safer public label is not available. A broad label means the row is known but its exact friendly name is unresolved.

## Phase Conditions

Spawner phase conditions are read only. The selected encounter details and the linked table's Conditions cell show the interpreted rule for that exact spawner. Known operator codes mean: 1 exactly, 2 anything except, 3 after, 4 before, 5 at or after, 6 at or before, and 8 inclusive range. Unknown operators retain their raw code and values. Hover the Spawner cell to see only the stored phase numbers.

The Advanced Encounter Data section can also show **Shared encounter row conditions**. These belong to the shared Pokemon encounter row, not the selected spawner. The two condition layers can legitimately contain different phase values. Effective availability is where the spawner conditions and shared encounter row conditions overlap, together with time, weather, and other stored gates. Shared row conditions keep their raw name, operator, group, and parameters because safe authoring rules are not fully established.

## What You Can Edit

Shared Pokemon record fields:

* species and form;
* held item;
* gender, ability mode, nature, and shiny behavior;
* minimum and maximum level;
* shared Alpha chance and level bonus when the source uses supported values;
* random or guaranteed-perfect IV presets, plus six individual IV values in Custom mode;
* four explicit moves or the game's automatic move generation.

Selected placement and spawner fields:

* raw slot Weight;
* Slot Max Count;
* spawner Overall Min Count;
* spawner Overall Max Count.

Species choices come from Pokemon marked present in Z-A Pokemon Data. The editor shows the resulting Alpha level range as the base range plus the shared level bonus. Alpha chance can be edited from 0 through 99 percent when the stored value is a supported whole number, including structural Alpha references. A stored 100 percent value remains fixed. Rows shared by ordinary and structural Alpha consumers, plus fractional, missing, or unreadable values, remain read only. Invalid base, Alpha, or overall count ranges are rejected.

Gender, ability, nature, shiny, IV preset, held item, and move fields use supported choices instead of accepting arbitrary numbers. Custom IV values accept `-1` for random or `0` through `31` for a fixed value. Changing any move creates an explicit four-move list. Set all four fields to **Default moves** to return the row to automatic move generation.

Gender choices use the actual encounter values: `-1` Random or species default, `0` Male, `1` Female, and `2` Genderless.

Weight is a raw relative selection value and does not need to total 100. Its listed share is not a guaranteed spawn probability because time, weather, quest eligibility, and count caps can still change the result. Slot Max Count limits the selected slot. Overall Min Count and Overall Max Count control the selected spawner's total population and update all of its mapped appearance objects together.

When a stored Weight, Slot Max Count, or appearance count is omitted as a default, the field remains read only rather than being rebuilt unsafely. Time, weather, phase, and other placement-specific conditions remain inspection values. Each linked placement rolls the shared Alpha chance independently. Adding and removing slots is not supported.

## Boss Strength Multipliers

Verified boss placements with an existing six-stat Strengthen block expose HP, Attack, Defense, Special Attack, Special Defense, and Speed multipliers. These values belong to the shared encounter row, so every placement that references that row receives the same result.

The stored unit is tenths: `10` means 1.0x and `220` means 22.0x. A stored value of `0` disables that stat override. HP accepts 0 through 65535; the other five stats accept 0 through 255.

For example, setting HP to `220` and Speed to `0` requests a 22.0x HP override while leaving the Speed override disabled. It does not set Speed to a literal zero stat.

Strength controls stay read only on ordinary encounters, on boss rows with no materialized Strengthen block, or when all six stored values cannot be represented safely. KM Editor does not create a missing block merely because the selected group is labeled as a boss.

**Apply to Entire Zone** stages the selected row's minimum and maximum levels for every editable encounter row in the current zone. Shared rows are updated once, and unrelated drafts remain staged.

## Primary Scripted Boss Actions

Primary scripted bosses have two different move surfaces:

* The encounter row's four stored moves are ordinary encounter storage.
* The boss controller chooses its effective action pool through separate selector cells, then invokes an exact Normal, Plus, or Boss runtime move and timing profile.

For every known primary controller lineage, KM Editor follows the immutable spawner/controller identity rather than the editable species or form. Changing the spawned Pokemon therefore does not turn one boss controller into another. On these primary rows, the four encounter move controls are hidden because changing them would not replace the scripted action pool.

```mermaid
flowchart LR
    A["Primary boss controller"] --> B["Fixed action membership and choreography"]
    B --> C["Writable selector cell"]
    C --> D["Reviewed runtime variant plus base move ID"]
    D --> E["Exact battle and timing rows"]
    F["Phase or form schedule"] -.->|Locked context| B
    G["Four stored encounter moves"] -.->|Storage, not controller action pool| A
```

An editable selector changes only its move target. Action membership, action order, weights, conditions, phase or transformed-form schedule, movement, positioning, and choreography remain fixed. Timing-only Bounce and Splash helpers plus script-only clone, nightmare, or other controller mechanics remain locked.

Selector ownership can be global. If several profiles use one selector cell, one staged replacement updates every owner and the pending summary lists the shared scope. The replacement must have an unambiguous battle payload and matching timing profile for the exact Normal, Plus, or Boss variant carried by that selector. An invalid active reference can remain repairable when the base owner and replacement catalog are still verified.

All 27 primary controller profiles have a verified stage and HP-band model. Keep the two terms separate:

* **Battle Stage** is a chained battle or form segment, such as Kyogre followed by Primal Kyogre.
* **HP Phase** is a health band inside one stage.

Ordinary stages use two phases:

| HP Phase | Health range |
| --- | --- |
| HP Phase 1 | `50% < HP <= 100%` |
| HP Phase 2 | `0% < HP <= 50%` |

Exact 50 percent belongs to HP Phase 2. No verified live boss spawner uses a third HP phase.

Kyogre, Groudon, Rayquaza, and Darkrai instead show one `0% < HP <= 100%` band in each chained form stage. Zygarde shows the two 50/50 HP Phases separately in each of its three form stages. The action pool is stage-local: the editor does not display a persistent union of every form's moves.

An action's badges show when the controller can schedule that slot, not a guaranteed use. A replacement inherits the same stage and phase schedule. Banette's two HP bands are verified, but its selector scheduling remains marked unverified because the native warp dispatch cannot be phase-traced safely. The exact event that advances a chained Battle Stage and whether HP carries or resets remain unclaimed.

## Follower Actions And Fixed-Perch Spawns

Choose a species and form for each supporter in Wild Encounters. Open **Boss Actions** and set its three attacks. The four ordinary encounter moves do not control these attacks.

| Battle | Independent slots | Original attacks |
| --- | --- | --- |
| Rogue Mega Beedrill | Kakuna | Harden, String Shot, Poison Sting |
| Rogue Mega Beedrill | Beedrill | String Shot, Poison Sting, Pin Missile |
| Rogue Mega Barbaracle | First Binacle group | Water Gun, Slash, Bulldoze |
| Rogue Mega Barbaracle | Second Binacle group | Water Gun, Slash, Bulldoze |

Both Binacle groups start with the same attacks. Each group has its own selectors. For example, replace both groups with Ariados and give one Flamethrower and the other Ice Beam. Each slot uses its chosen moves across battle modes, with its original timing and targeting.

For an existing mod, apply a supporter edit to install the updated scripts. Review the spawners, move selectors, and model files in [Changes](Changes-and-Apply). Existing move edits carry over when the slots separate. The game identifies each group by its spawner. KM Editor builds missing `_follower.trpokecfg` files from the active model configurations and keeps existing files. Conflicting or incomplete supporter data blocks Apply.

Banette clones still mirror the five effective moves of the primary Rogue Mega Banette. Edit those shared selectors on the primary encounter.

### Rogue Mega positions

In the second and sixth battles, slot 1 starts in the center, slot 2 on the left, and slot 3 on the right. To correct an existing team that overlaps with a small or medium lead, apply an edit to that team. Custom intros stay intact. Returning both teams to their original leads restores the original intro.

### Fixed perches

The special-spawn compatibility layer recognizes all four Squawkabilly plumage forms as safe fixed-perch replacements. When one of those forms occupies a supported perch, KM Editor preserves or restores the base perch action and tags. Other incompatible replacements lose only the verified physical attachment behavior and keep unrelated encounter and placement data.

## Temporary Partner Lucario

The base Absol story fight exposes a separate **Temporary Partner Lucario** card for the player's level 28 battle partner. It can edit the fixed level, species, form, held item, gender, ability, nature, shiny mode, four moves, and IV settings stored on that exact partner row.

The editor locates AZ's temporary Lucario by unique ID, group, and position within the group. Adding field records before that group leaves the partner available. Duplicate or misplaced records still block editing.

This is not the level 50 Gift Lucario. The partner and gift use separate Pokemon rows, and changing or restoring one leaves the other unchanged. The partner card appears only when the exact Absol fight and partner identity can be verified.

Changing the partner's species, form, or held item can disrupt scripted Mega Evolution behavior. KM Editor warns about that relationship but keeps the bounded fields available. **Revert to Vanilla** on the partner card restores every supported partner field through the same reviewed Changes flow.

## Advanced Encounter Data

Unknown structural values remain visible and read only:

* raw talent scale and talent V count;
* strengthen values when the selected row is not an editable materialized boss owner;
* explicit or automatic move storage state;
* shared encounter row conditions;
* item drop records.

These values round-trip unchanged when other supported fields are edited. Their complete runtime semantics or safe authoring rules are not established, so KM Editor does not offer direct editing.

## Native Web Placements

When a native web placement changes to a species or form that does not use web behavior, Wild Encounters removes only the verified web-specific action and branch tag. Encounter links, conditions, weights, counts, positions, and unrelated consumers remain unchanged.

Existing affected KM Editor output is repaired the next time any Wild Encounters change is reviewed and applied. Returning the placement to a verified native web species and form restores the preserved web behavior. Structurally different or unsafe placement data is left unchanged with a diagnostic.

## Revert A Selected Encounter To Vanilla

Choose **Start Editing**, then choose **Revert to Vanilla** to stage the verified base values for the selected encounter. This restores species, form, held item, gender, ability, nature, shiny behavior, levels, Alpha settings, moves, IVs, editable boss Strengthen values, the selected slot's Weight and Slot Max Count, and the selected spawner's Overall Min Count and Overall Max Count.

Shared encounter-row values return to vanilla for every linked placement that uses that row, including the exact raw talent encoding behind its IV settings. Weight and Slot Max Count remain limited to the selected slot. Overall Min Count and Overall Max Count return to vanilla for the owning spawner without changing sibling slot values.

Boss action selectors are a separate owner. Reverting the encounter row does not cancel or restore staged selector replacements. Restore or change those selector cells explicitly from the Boss Actions panel.

The action uses the normal Review and Apply workflow and never writes output directly. A local draft on the selected encounter must be staged or discarded first. Unrelated pending edits and drafts remain in place, and selecting an encounter that is already vanilla clears only its matching pending values.

In Wild Zone 17, replacing a member of the original Pyroar pack updates its special spawn settings so the replacement can appear. Returning the slot to its original species and form restores the original pack behavior.

Numbered Wild Zone spawners use the same **Spawner N** order here and in Placement. In edit mode, select a numbered Wild Zone slot and set **Map silhouette** to **Included** or **Not included**, then stage the encounter changes and review them in **Changes**. This setting belongs to the selected slot. Duplicate spawners and alternate forms can share one species silhouette, so the entry can remain on the map while another slot for that species still contributes. Individual map markers follow their own rules.

Alpha backed rows referenced by wild spawners stay in Wild Encounters. If a spawner reference cannot be resolved to a loaded encounter row, KM Editor reports it and does not pretend the row is safe to edit.

See also: [[Changes and Apply]], [[Placement Editor|Legends-Z-A-Placement-Editor]], [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Moves Editor|Legends-Z-A-Moves-Editor]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
