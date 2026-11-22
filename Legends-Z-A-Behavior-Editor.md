# Legends Z-A Behavior Editor

Behavior edits wild Pokemon temperament, perception and home range in Legends Z-A. It appears directly below Pokemon in Editors. It changes species resources, with species-level city roaming controls and separate city temperament controls. Encounter placement and battle actions remain separate systems.

## Use The Editor

1. Validate the Z-A project and open **Editors > Behavior**.
2. Search for the resource and check its species, form, gender, source and current tags.
3. Start editing, choose a temperament preset or change the supported numeric fields, then stage.
4. Review the pending Behavior changes in **Changes** and apply the chosen output layout.
5. Use **Restore to Vanilla** for the selected resource when you want its original tags and values back, then review and apply the restoration.

## Presets And Bounds

The six presets are Aggressive, Gentle variants 1, 2 and 4, Timid, and Sluggish. Choosing a preset replaces the owned temperament family while preserving unrelated context tags. A custom tag combination stays identifiable instead of being relabeled as a known preset. Gentle does not promise that a Pokemon will never retaliate.

| Field | Accepted storage range | Original values observed |
| --- | --- | --- |
| Horizontal viewing angle | Nonnegative finite float32 | 120 |
| Vertical viewing angle | Nonnegative finite float32 | 60 |
| Sight range | Nonnegative finite float32 | 6 to 15 |
| Hearing range | Nonnegative finite float32 | 6 to 20 |
| Home range | Nonnegative finite float32 | 5 to 30 |

The numeric storage maximum is approximately `3.4028235e38`. The original ranges are guidance, not a verified gameplay safe maximum. Negative values, infinity and NaN are invalid. Use small deliberate changes and check their effect in the intended encounter.

For example, change sight range from 15 to 10 and leave hearing unchanged. Review should show only the intended numeric field. Returning to vanilla restores the original value without resetting unrelated Pokemon personal data.

## City Roaming And Temperament

City roaming is editable for every species and applies across its forms and resource variants. Species that roam in the base game display their native behavior and can have it turned off. Species with native routines available to enable can use those routines. Where native routines are unavailable, choose **Ground** or **Hover**, or keep **Game Default**. The selected preset applies to ordinary city spawns with a home point. Encounter setup, terrain, and available attack routines still affect what a pokemon does.

**Temperament outside Wild Zones** is independent of roaming. Choose **Game Default**, **Aggressive**, **Gentle**, **Timid**, or **Sluggish** for ordinary city spawns using the selected behavior resource. Game Default leaves the native city rules in charge. Alpha rules remain separate. Base temperament, perception values, and combat data retain their current values.

For example, enable city roaming for a species and select Aggressive outside Wild Zones. Review shows the independent changes. Restoring the selected behavior resource to vanilla clears its city temperament override while retaining the separate roaming setting.

Stage both controls in Behavior, then review and choose an output in the sidebar **Changes** page.

## Initialization And Runtime Limits

Some resources omit initial wild tags. The explicit initialization action adds the usual wild state and team tags and supplies a temperament if none exists. Initialization alone does not create location specific roaming templates, movement modes or attack definitions. Use the separate city roaming controls to choose how the species moves outside Wild Zones. A substituted Pokemon can still stand still when another system lacks the necessary behavior for that location.

Do not infer that copying another species' tags or making a Pokemon aggressive guarantees roaming or attacks. The editor's resource identity and the encounter's runtime selection are different layers.

## Data And Ownership

Cataloged resources live under `param_chr/data/character/pokemon/wild_single/`, with their identities provided by the catalog rather than guessed model filenames. The current catalog contains 418 resources. Tags describe initial temperament and context; the five numeric fields control perception and home range. Forms or genders can fall back to a shared resource at runtime, so check the actual resource being edited.

Changes supports Standalone, Trinity Mod Manager, Trinity Bypass, and ZA Recomp output. Missing output falls back to vanilla, and restoration owns only the selected behavior fields and tags. Independent Pokemon and Items changes can share a reviewed session when valid. Changed sources require another review.

Related: [Pokemon](Legends-Z-A-Pokemon-Editor), [Wild encounters](Legends-Z-A-Wild-Encounters-Editor), [Mod Merger](Legends-Z-A-Mod-Merger), [Sword and Shield Behavior](Behavior-Editor).
