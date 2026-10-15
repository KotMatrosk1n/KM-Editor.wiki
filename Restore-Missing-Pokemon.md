# Restore Missing Pokemon

Restore selected Pokemon that have native species slots but no complete playable resources in Sword and Shield. KM Editor converts the required assets from your own donor RomFS, prepares compatible gameplay defaults, and makes enabled Pokemon available to the other supported editors.

## How To Use It

1. Validate a Sword or Shield project and open **Restore Missing Pokemon** under Advanced Editors.
2. Select the matching S/V or Z-A donor RomFS folder and an **Oodle support folder**. Browse buttons select folders, and automatic discovery can locate compatible compression support.
3. Select **Start Editing**, then **Prepare assets** for the Pokemon you want. Preparation is separate from installing it into output.
4. Enable each prepared Pokemon individually and stage the selection. Review and Apply in **Changes**.
5. Assign encounters, gifts, or teams in their editors. Restoration alone does not place Pokemon in the world.

Donor and support folders remain saved until you change them. Preparation reuses a compatible existing donor cache. If one is unavailable, it prepares the required source data in a temporary session cache that is removed when the editor closes. Prepared restoration packages and project ownership are separate from that temporary cache.

## Available Conversions

Every entry below currently has **Testing** status. This is not a guarantee that every animation, scene, or gameplay context has been verified. Other missing Pokemon remain listed as unsupported until a conversion is implemented.

| Donor | Independently selectable species |
| --- | --- |
| Scarlet and Violet | Ekans (23), Arbok (24), Piplup (393), Prinplup (394), Empoleon (395) |
| Legends Z-A | Weedle (13), Kakuna (14), Beedrill (15), Pidgey (16), Pidgeotto (17), Pidgeot (18), Kecleon (352) |

Conversions include normal and shiny models, textures, supported source animations and facial channels, cries, party icons, gameplay defaults, camp resources, and ordinary Dynamax resources. They do not add Mega Evolution, Gigantamax forms, or mechanics absent from Sword and Shield. S/V and Z-A use separate conversion pipelines. No donor game assets are bundled with KM Editor.

## Individual Selection And References

Species retain their original IDs. Selecting Piplup does not require Prinplup or Empoleon. Default evolution links are suspended while their target is absent; breeding defaults are suspended while the required hatch species is absent. Compatible defaults return when those dependencies are enabled. Custom edits and external assignments retain their own ownership.

The supported Pokemon, trainer, encounter, gift, trade, rental, raid, and other dependent editors use the effective restoration selection. Stage the restoration before choosing it as a dependency elsewhere. Mode specific restrictions still apply. Merely setting a presence field is not a substitute for the required assets.

For example, prepare and stage Piplup, then assign it to a trainer and review the combined changes. To remove it later, first clear that trainer reference and any other reported references. A removal cannot leave a team pointing at missing resources.

## Disable Or Remove Assets

| Action | Result after Review and Apply |
| --- | --- |
| Disable the Pokemon | Deactivates its restoration while retaining prepared defaults and compatible customizations for reuse. |
| **Remove Assets** | Removes the Pokemon's owned restoration resources and retires its owned model customizations, including pending model edits for that species. |
| Prepare again | Builds a new preparation after removal; an obsolete completed job cannot reactivate removed assets. |

The red **Remove Assets** button replaces Prepare assets once preparation exists. It stages a removal rather than immediately deleting project files. Reference checks apply to both deactivation and removal. Independent Pokemon, other editor changes, and unrelated output remain preserved. Cleanup retains packages needed by checkpoints or recovery; an asset can therefore remain in private recovery storage after its active output is removed.

```mermaid
flowchart LR
    A["Donor resources"] --> B["Prepare and verify conversion"]
    B --> C["Stage individual species"]
    C --> D["Review references and output"]
    D --> E["Apply restoration"]
    E --> F["Edit data or models"]
    F --> G["Clear references and stage removal"]
    G --> D
```

## Data, Assets, And Ownership

The restoration contributes selected records to `personal_total.bin`, `wazaoboe_total.bin`, evolution and egg move data, and complete resource identities in `poke_resource_table.gfbpmcatalog`. Model and audio resources are tracked alongside those semantic contributions. Shared files are composed at their supported record boundaries, so another Pokemon's changes are not replaced with the donor's data.

Definitions, prepared defaults, current output, and customizations are distinct layers. [3D Model Editor](3D-Model-Editor) can preview enabled restored models and edit their supported textures and materials. Its original/reset source is the converted restoration default, since no complete native model exists for that slot. Model revisions remain associated with the species so removal can retire them safely. Unrecognized external restorations are not automatically adopted or deleted.

Unsupported donor moves are omitted from learnsets, egg moves, and machine compatibility, using Sword and Shield's native move usability rules. Their IDs are reported during preparation. Compatible ability slots are retained. An unsupported slot uses another compatible ability belonging to that same donor species and form, preferring normal slots before the hidden slot. If none qualifies, preparation stops. The converter does not invent a different species' ability or implement a new ability mechanic.

Current conversions use source models shared by both sexes. Both donor pipelines audit gender resources and reject an unimplemented distinct female model instead of silently substituting the male model. Future Pokemon with distinct female resources need their own supported conversion.

## Recovery And Limits

Review checks the current source and output again. Changed sources, unresolved references, ambiguous external edits, or conflicting resource ownership can block Apply. Resolve the reported conflict and review again. Donor relocation does not erase readable installed output, but rebuilding assets needs the required donor files. [Output Safety And Recovery](Output-Safety-And-Recovery) explains checkpoints and interrupted writes.

Related: [Pokemon Editor](Pokemon-Editor), [3D Model Editor](3D-Model-Editor), [Sound Studio](Sound-Studio), and [Changes and Apply](Changes-and-Apply).
