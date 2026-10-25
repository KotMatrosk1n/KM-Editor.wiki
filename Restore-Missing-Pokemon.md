# Restore Missing Pokemon

Restore selected Pokemon that have native species slots but no complete playable resources in Sword and Shield. KM Editor converts the required assets from your own donor RomFS, prepares compatible gameplay defaults, and makes enabled Pokemon available to the other supported editors.

## How To Use It

1. Validate a Sword or Shield project and open **Restore Missing Pokemon** under Advanced Editors.
2. Select the matching S/V or Z-A donor RomFS folder and an **Oodle support folder**. Browse buttons select folders, and automatic discovery can locate compatible compression support. A separate PLA folder can be saved for future sources; it does not enable PLA conversions.
3. Select **Start Editing**, then **Prepare assets** for the Pokemon you want. Preparation is separate from installing it into output.
4. Enable each prepared Pokemon individually and stage the selection. Review and Apply in **Changes**.
5. Assign encounters, gifts, or teams in their editors. Restoration alone does not place Pokemon in the world.

Donor and support folders remain saved until you change them. Preparation reuses a compatible existing donor cache. If one is unavailable, it prepares the required source data in a temporary session cache that is removed when the editor closes. Prepared restoration packages and project ownership are separate from that temporary cache.

## Available Conversions

Every entry below currently has **Testing** status. This is not a guarantee that every animation, scene, or gameplay context has been verified. Other missing Pokemon remain listed as unsupported until a conversion is implemented.

| Donor | Independently selectable species |
| --- | --- |
| Scarlet and Violet | Ekans (23), Arbok (24), Geodude (74), Graveler (75), Golem (76), Alolan Geodude (74, form 1), Alolan Graveler (75, form 1), Alolan Golem (76, form 1), Cyndaquil (155), Quilava (156), Typhlosion (157), Turtwig (387), Grotle (388), Torterra (389), Chimchar (390), Monferno (391), Infernape (392), Piplup (393), Prinplup (394), Empoleon (395), Snivy (495), Servine (496), Serperior (497), Oshawott (501), Dewott (502), Samurott (503) |
| Legends Z-A | Weedle (13), Kakuna (14), Beedrill (15), Pidgey (16), Pidgeotto (17), Pidgeot (18), Chikorita (152), Bayleef (153), Meganium (154), Totodile (158), Croconaw (159), Feraligatr (160), Kecleon (352), Tepig (498), Pignite (499), Emboar (500), Chespin (650), Quilladin (651), Chesnaught (652), Fennekin (653), Braixen (654), Delphox (655), Froakie (656), Frogadier (657), Greninja (658) |

There are 51 selectable species and form entries across 48 species, including all Johto, Sinnoh, Unova, and Kalos starter families. Geodude, Graveler, and Golem each have independent base and Alolan entries. Other Mega, regional, Origin, and Primal candidates remain unsupported unless explicitly offered for preparation. Reserved rows alone do not install assets or enable forms. The starter restorations use their base forms, not Hisuian evolutions or Mega forms.

Froakie can briefly show blank eyes during battle entry before returning to its normal appearance. Testing status remains important even when a model looks correct in the preview or Summary screen.

Conversions include normal and shiny models, textures, supported source animations and facial channels, cries, party icons, gameplay defaults, camp resources, and ordinary Dynamax resources. They do not add Mega Evolution, Gigantamax forms, or mechanics absent from Sword and Shield. S/V and Z-A use separate conversion pipelines. No donor game assets are bundled with KM Editor.

## Individual Selection And References

Species retain their original IDs. Selecting Piplup does not require Prinplup or Empoleon. Default evolution links are suspended while their target is absent; breeding defaults are suspended while the required hatch species is absent. Compatible defaults return when those dependencies are enabled. Custom edits and external assignments retain their own ownership.

The supported Pokemon, trainer, encounter, gift, trade, rental, raid, and other dependent editors use the effective restoration selection. Stage the restoration before choosing it as a dependency elsewhere. Mode specific restrictions still apply. Merely setting a presence field is not a substitute for the required assets.

For example, prepare and stage Piplup, then assign it to a trainer and review the combined changes. To remove it later, first clear that trainer reference and any other reported references. A removal cannot leave a team pointing at missing resources.

## Update Assets Without Removing References

Choose **Update Asset** beside Remove Assets when a newer revision is available for that owned restoration. Reopening the editor does not advertise an update for an unchanged revision. The action prepares current assets and creates an explicit update draft for Stage, Review, and Apply. Existing encounter, trainer, and other editor assignments remain in place, and the Pokemon keeps its enabled or disabled state.

The update compares previous prepared defaults, current owned content, and newly prepared defaults. Unchanged personal fields and learnsets receive the newer defaults. Customized stats, individual compatibility flags, edited learnsets, and compatible independent gameplay or icon edits remain authored changes. Compatible model archives preserve independent member edits; conflicting members, changed customized graph structures, and incompatible loose model overrides stop the update instead of silently dropping them.

For example, updating an Oshawott model does not require removing Oshawott from a wild encounter first. A custom Attack stat remains custom, while an unchanged default learnset can receive a newer supported default. If the update conflicts with a custom model member, resolve that conflict before applying.

Preparation alone does not write output. Canceling an update prevents a late preparation result from staging an unwanted operation. Ordinary enable/disable actions keep using the installed package unless an update is explicitly staged.

## Disable Or Remove Assets

| Action | Result after Review and Apply |
| --- | --- |
| Disable the Pokemon | Deactivates its restoration while retaining prepared defaults and compatible customizations for reuse. |
| **Remove Assets** | Removes the Pokemon's owned restoration resources and retires its owned model customizations, including pending model edits for that species. |
| Prepare again | Builds a new preparation after removal; an obsolete completed job cannot reactivate removed assets. |

Owned restorations offer **Remove Assets** and offer **Update Asset** when a newer revision exists. Remove Assets stages a removal rather than immediately deleting project files. Reference checks apply to deactivation and removal, not to a supported in place asset update. Independent Pokemon, other editor changes, and unrelated output remain preserved. Apply releases unused prepared assets after removal, while retaining packages needed by checkpoints or recovery.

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

The Alolan Geodude family uses form 1 and reserved personal rows. Each form owns its models, icons, learnsets, evolution data, and cry identities. Shared form headers and Camp resources are composed from the enabled selections, so removing one family member does not remove another member's resources. For example, Alolan Graveler can remain enabled while base Graveler is disabled; its regional evolution target still requires Alolan Golem to be available.

Large valid restoration collections remain eligible even when their combined resources exceed the catalog's retained buffer budget. The budget limits cached data, not how many valid Pokemon can be selected. Missing or malformed individual resources still make that identity unavailable until repaired.

The restoration contributes selected records to `personal_total.bin`, `wazaoboe_total.bin`, evolution and egg move data, and complete resource identities in `poke_resource_table.gfbpmcatalog`. Model and audio resources are tracked alongside those semantic contributions. Shared files are composed at their supported record boundaries, so another Pokemon's changes are not replaced with the donor's data.

Definitions, prepared defaults, current output, and customizations are distinct layers. [3D Model Editor](3D-Model-Editor) can preview enabled restored models and edit their supported textures and materials. Its original/reset source is the converted restoration default, since no complete native model exists for that slot. Model revisions remain associated with the species so removal can retire them safely. Unrecognized external restorations are not automatically adopted or deleted.

Unsupported donor moves are omitted from learnsets, egg moves, and machine compatibility, using Sword and Shield's native move usability rules. Their IDs are reported during preparation. Compatible ability slots are retained. An unsupported slot uses another compatible ability belonging to that same donor species and form, preferring normal slots before the hidden slot. If none qualifies, preparation stops. The converter does not invent a different species' ability or implement a new ability mechanic.

Both donor pipelines audit gender resources. The supported Meganium conversion includes its distinct female model. Other distinct gender resources require their own supported conversion rather than silently substituting a different model.

Current preparations include detailed bounded textures, neutral ordinary material response, dedicated static party miniatures, and separate field and battle idle behavior. Specialized eyes and flames use species specific adapters. Saved prepared packages retain their original bytes until an explicit update regenerates them.

## Sound Memory And Existing Installations

Reviewed restoration Apply installs the required sound memory changes for the supported Sword and Shield 1.3.2 executable. The complete changes raise the resident sound pool and its parent/global budgets; increasing only the pool is not equivalent. Disable older standalone sound memory patches rather than stacking them over the integrated output.

Use Update Asset and the normal Stage, Review, and Apply workflow to refresh an older owned restoration without removing its assignments. Copied supported output keeps the model dependencies needed by reviewed Apply; unknown ownership and conflicting external changes still require resolution.

## Recovery And Limits

Review checks the current source and output again. Changed sources, unresolved references, ambiguous external edits, or conflicting resource ownership can block Apply. Resolve the reported conflict and review again. Donor relocation does not erase readable installed output, but rebuilding assets needs the required donor files. [Output Safety And Recovery](Output-Safety-And-Recovery) explains checkpoints and interrupted writes.

Related: [Pokemon Editor](Pokemon-Editor), [3D Model Editor](3D-Model-Editor), [Sound Studio](Sound-Studio), and [Changes and Apply](Changes-and-Apply).
