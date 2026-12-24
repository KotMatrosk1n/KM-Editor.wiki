# Restore Missing Pokemon

Restore supported species and forms that lack complete playable resources in Sword and Shield. KM Editor converts the required assets from your own donor RomFS, prepares compatible gameplay defaults, and makes enabled Pokemon available to the other supported editors.

## How To Use It

1. Validate a Sword or Shield project and open **Restore Missing Pokemon** under Advanced Editors.
2. Set the donor RomFS listed for the Pokemon below. The editor has separate paths for Scarlet and Violet, Legends Z-A, and Legends Arceus. Set an **Oodle support folder** if compatible compression support is needed and cannot be found automatically.
3. Select **Start Editing**, then **Prepare assets** for the Pokemon you want. Watch the preparation panel for the current asset or data file, such as a texture, model, or sound. Preparation is separate from installing it into output.
4. Enable each prepared Pokemon individually and stage the selection. Review and Apply in **Changes**.
5. Assign encounters, gifts, or teams in their editors. Restoration alone does not place Pokemon in the world.

The list starts at a larger height. Drag the divider beneath it to resize the list, or use **Search species or number** to find an entry. **Restoration repairs** shows the status of supported fixes.

Donor and support folders remain saved until you change them. Preparation reuses a compatible existing donor cache. If one is unavailable, it prepares the required source data in a temporary session cache that is removed when the editor closes. Prepared restoration packages and project ownership are separate from that temporary cache.

## Check an existing installation

Identify a row by its sprite, number, and name. Check the form before changing it. **Check Integrity** can stage two repairs for installed forms. Review the proposed changes in **Changes** and apply them together if needed.

* If a wild pokemon appears but contact never starts a battle, check for missing encounter behavior. The repair adds missing species and form pairs to `symbol_encount_mons_param.bin` using a similarly sized roaming pokemon with a positive collision radius. Existing movement and collision settings stay intact. An entry for Geodude does not cover Alolan Geodude.
* If a cry sounds quiet, the repair compares it with native cries of the same kind and adjusts playback gain in `Common.bnk` by up to 8 dB. Recordings, pitch, muted layers, and custom volume overrides stay intact. Running the check again does not keep increasing the volume.

New restorations include these adjustments where applicable. You can edit a generated encounter entry in **Behavior**. A customized entry remains a reference that you must resolve before removing the restoration.

## Accept compatible files

If another edit changed your restoration tables, choose **Start Editing**, open **File tracking**, and choose **Accept Current Files**. Review and apply the tracking update. When only tracking changes, the game files stay in place.

KM Editor checks the table layout, row counts, and form mappings against the base game and enabled restorations. A learnset edit to `wazaoboe_total.bin` can also depend on `personal_total.bin`. Compatible changes such as custom learnsets or zero EV and EXP yields are preserved. Tracking cannot recreate missing restoration history from mod files alone. Review again if a file changes after review.

## Donor Selection And Regional Evolutions

Registered restorations use the donor defined for that exact species and form. Hisuian Qwilfish, Sliggoo, and Goodra use the Scarlet and Violet donor folder. Set that folder even if another planned form of the species lists a different donor. Basculegion Female and Enamorus Therian Forme retain their own names and independently selectable entries. Preparation and update progress include the full form name.

Hisuian Sliggoo and Hisuian Decidueye add a regional evolution route to an existing native parent table. Enabling, disabling, or removing either restoration changes only its matching regional route and preserves other Goomy or Dartrix routes, including unrelated external edits. Their added routes retain the Dusk Stone condition. Existing prepared bundles remain usable. A conflicting external regional route still requires explicit adoption; malformed, ambiguous, or full tables can block the operation.

Staging reports progress through the selected restorations, shared validation, and the refreshed catalog. Preparation, staging, and Apply remain separate operations.

## Restoration Catalog

KM Editor 2.7.3 offers **423** independently selectable entries in Sword and Shield. There are **331 regular species and forms**, including Primal forms, and **92 Mega forms**. All are marked **In testing**. Coverage can vary by animation, scene, and gameplay context.

The tables use National Pokédex order and group regional variants under the species’ original region. Each listed form is a separate selection. **Base** means the ordinary form. An empty column means this catalog has no restoration in that category for the species.

Donor abbreviations are **S/V** for Scarlet and Violet, **Z-A** for Legends Z-A, and **PLA** for Legends Arceus. The abbreviation after each regular form or group identifies its donor. All Mega forms use Z-A.

[Kanto](#kanto) · [Johto](#johto) · [Hoenn](#hoenn) · [Sinnoh](#sinnoh) · [Unova](#unova) · [Kalos](#kalos) · [Alola](#alola) · [Galar](#galar) · [Hisui](#hisui) · [Paldea](#paldea)

### Kanto

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0003 | Venusaur |  | Mega |
| 0006 | Charizard |  | Mega X, Mega Y |
| 0009 | Blastoise |  | Mega |
| 0013 | Weedle | Base (Z-A) |  |
| 0014 | Kakuna | Base (Z-A) |  |
| 0015 | Beedrill | Base (Z-A) | Mega |
| 0016 | Pidgey | Base (Z-A) |  |
| 0017 | Pidgeotto | Base (Z-A) |  |
| 0018 | Pidgeot | Base (Z-A) | Mega |
| 0023 | Ekans | Base (S/V) |  |
| 0024 | Arbok | Base (S/V) |  |
| 0026 | Raichu |  | Mega X, Mega Y |
| 0036 | Clefable |  | Mega |
| 0046 | Paras | Base (PLA) |  |
| 0047 | Parasect | Base (PLA) |  |
| 0048 | Venonat | Base (S/V) |  |
| 0049 | Venomoth | Base (S/V) |  |
| 0056 | Mankey | Base (Z-A) |  |
| 0057 | Primeape | Base (Z-A) |  |
| 0058 | Growlithe | Hisuian (S/V) |  |
| 0059 | Arcanine | Hisuian (S/V) |  |
| 0065 | Alakazam |  | Mega |
| 0069 | Bellsprout | Base (Z-A) |  |
| 0070 | Weepinbell | Base (Z-A) |  |
| 0071 | Victreebel | Base (Z-A) | Mega |
| 0074 | Geodude | Base, Alolan (S/V) |  |
| 0075 | Graveler | Base, Alolan (S/V) |  |
| 0076 | Golem | Base, Alolan (S/V) |  |
| 0080 | Slowbro |  | Mega |
| 0084 | Doduo | Base (S/V) |  |
| 0085 | Dodrio | Base (S/V) |  |
| 0086 | Seel | Base (S/V) |  |
| 0087 | Dewgong | Base (S/V) |  |
| 0088 | Grimer | Base, Alolan (S/V) |  |
| 0089 | Muk | Base, Alolan (S/V) |  |
| 0094 | Gengar |  | Mega |
| 0096 | Drowzee | Base (S/V) |  |
| 0097 | Hypno | Base (S/V) |  |
| 0100 | Voltorb | Base, Hisuian (S/V) |  |
| 0101 | Electrode | Base, Hisuian (S/V) |  |
| 0115 | Kangaskhan |  | Mega |
| 0121 | Starmie |  | Mega |
| 0127 | Pinsir |  | Mega |
| 0130 | Gyarados |  | Mega |
| 0142 | Aerodactyl |  | Mega |
| 0149 | Dragonite |  | Mega |
| 0150 | Mewtwo |  | Mega X, Mega Y |

### Johto

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0152 | Chikorita | Base (Z-A) |  |
| 0153 | Bayleef | Base (Z-A) |  |
| 0154 | Meganium | Base (S/V) | Mega |
| 0155 | Cyndaquil | Base (S/V) |  |
| 0156 | Quilava | Base (S/V) |  |
| 0157 | Typhlosion | Base, Hisuian (S/V) |  |
| 0158 | Totodile | Base (Z-A) |  |
| 0159 | Croconaw | Base (Z-A) |  |
| 0160 | Feraligatr | Base (Z-A) | Mega |
| 0161 | Sentret | Base (S/V) |  |
| 0162 | Furret | Base (S/V) |  |
| 0167 | Spinarak | Base (Z-A) |  |
| 0168 | Ariados | Base (Z-A) |  |
| 0179 | Mareep | Base (Z-A) |  |
| 0180 | Flaaffy | Base (Z-A) |  |
| 0181 | Ampharos | Base (Z-A) | Mega |
| 0187 | Hoppip | Base (S/V) |  |
| 0188 | Skiploom | Base (S/V) |  |
| 0189 | Jumpluff | Base (S/V) |  |
| 0191 | Sunkern | Base (S/V) |  |
| 0192 | Sunflora | Base (S/V) |  |
| 0193 | Yanma | Base (S/V) |  |
| 0198 | Murkrow | Base (S/V) |  |
| 0200 | Misdreavus | Base (S/V) |  |
| 0203 | Girafarig | Base (S/V) |  |
| 0204 | Pineco | Base (S/V) |  |
| 0205 | Forretress | Base (S/V) |  |
| 0207 | Gligar | Base (S/V) |  |
| 0208 | Steelix |  | Mega |
| 0209 | Snubbull | Base (S/V) |  |
| 0210 | Granbull | Base (S/V) |  |
| 0211 | Qwilfish | Hisuian (S/V) |  |
| 0212 | Scizor |  | Mega |
| 0214 | Heracross |  | Mega |
| 0216 | Teddiursa | Base (S/V) |  |
| 0217 | Ursaring | Base (S/V) |  |
| 0218 | Slugma | Base (S/V) |  |
| 0219 | Magcargo | Base (S/V) |  |
| 0227 | Skarmory |  | Mega |
| 0228 | Houndour | Base (Z-A) |  |
| 0229 | Houndoom | Base (Z-A) | Mega |
| 0231 | Phanpy | Base (S/V) |  |
| 0232 | Donphan | Base (S/V) |  |
| 0235 | Smeargle | Base (S/V) |  |
| 0248 | Tyranitar |  | Mega |

### Hoenn

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0254 | Sceptile |  | Mega |
| 0257 | Blaziken |  | Mega |
| 0260 | Swampert |  | Mega |
| 0261 | Poochyena | Base (S/V) |  |
| 0262 | Mightyena | Base (S/V) |  |
| 0265 | Wurmple | Base (PLA) |  |
| 0266 | Silcoon | Base (PLA) |  |
| 0267 | Beautifly | Base (PLA) |  |
| 0268 | Cascoon | Base (PLA) |  |
| 0269 | Dustox | Base (PLA) |  |
| 0282 | Gardevoir |  | Mega |
| 0283 | Surskit | Base (S/V) |  |
| 0284 | Masquerain | Base (S/V) |  |
| 0285 | Shroomish | Base (S/V) |  |
| 0286 | Breloom | Base (S/V) |  |
| 0287 | Slakoth | Base (S/V) |  |
| 0288 | Vigoroth | Base (S/V) |  |
| 0289 | Slaking | Base (S/V) |  |
| 0296 | Makuhita | Base (S/V) |  |
| 0297 | Hariyama | Base (S/V) |  |
| 0302 | Sableye |  | Mega |
| 0303 | Mawile |  | Mega |
| 0306 | Aggron |  | Mega |
| 0307 | Meditite | Base (Z-A) |  |
| 0308 | Medicham | Base (Z-A) | Mega |
| 0310 | Manectric |  | Mega |
| 0311 | Plusle | Base (S/V) |  |
| 0312 | Minun | Base (S/V) |  |
| 0313 | Volbeat | Base (S/V) |  |
| 0314 | Illumise | Base (S/V) |  |
| 0316 | Gulpin | Base (Z-A) |  |
| 0317 | Swalot | Base (Z-A) |  |
| 0319 | Sharpedo |  | Mega |
| 0322 | Numel | Base (Z-A) |  |
| 0323 | Camerupt | Base (Z-A) | Mega |
| 0325 | Spoink | Base (Z-A) |  |
| 0326 | Grumpig | Base (Z-A) |  |
| 0331 | Cacnea | Base (S/V) |  |
| 0332 | Cacturne | Base (S/V) |  |
| 0334 | Altaria |  | Mega |
| 0335 | Zangoose | Base (Z-A) |  |
| 0336 | Seviper | Base (Z-A) |  |
| 0352 | Kecleon | Base (Z-A) |  |
| 0353 | Shuppet | Base (Z-A) |  |
| 0354 | Banette | Base (Z-A) | Mega |
| 0357 | Tropius | Base (S/V) |  |
| 0358 | Chimecho | Base (Z-A) | Mega |
| 0359 | Absol |  | Mega, Mega Z |
| 0362 | Glalie |  | Mega |
| 0370 | Luvdisc | Base (S/V) |  |
| 0373 | Salamence |  | Mega |
| 0376 | Metagross |  | Mega |
| 0380 | Latias |  | Mega |
| 0381 | Latios |  | Mega |
| 0382 | Kyogre | Primal (Z-A) |  |
| 0383 | Groudon | Primal (Z-A) |  |
| 0384 | Rayquaza |  | Mega |
| 0386 | Deoxys | Base, Attack, Defense, Speed (S/V) |  |

### Sinnoh

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0387 | Turtwig | Base (S/V) |  |
| 0388 | Grotle | Base (S/V) |  |
| 0389 | Torterra | Base (S/V) |  |
| 0390 | Chimchar | Base (S/V) |  |
| 0391 | Monferno | Base (S/V) |  |
| 0392 | Infernape | Base (S/V) |  |
| 0393 | Piplup | Base (S/V) |  |
| 0394 | Prinplup | Base (S/V) |  |
| 0395 | Empoleon | Base (S/V) |  |
| 0396 | Starly | Base (Z-A) |  |
| 0397 | Staravia | Base (Z-A) |  |
| 0398 | Staraptor | Base (Z-A) | Mega |
| 0399 | Bidoof | Base (PLA) |  |
| 0400 | Bibarel | Base (PLA) |  |
| 0408 | Cranidos | Base (S/V) |  |
| 0409 | Rampardos | Base (S/V) |  |
| 0410 | Shieldon | Base (S/V) |  |
| 0411 | Bastiodon | Base (S/V) |  |
| 0428 | Lopunny |  | Mega |
| 0429 | Mismagius | Base (S/V) |  |
| 0430 | Honchkrow | Base (S/V) |  |
| 0433 | Chingling | Base (Z-A) |  |
| 0445 | Garchomp |  | Mega, Mega Z |
| 0448 | Lucario |  | Mega, Mega Z |
| 0460 | Abomasnow |  | Mega |
| 0469 | Yanmega | Base (S/V) |  |
| 0472 | Gliscor | Base (S/V) |  |
| 0475 | Gallade |  | Mega |
| 0478 | Froslass |  | Mega |
| 0483 | Dialga | Origin (S/V) |  |
| 0484 | Palkia | Origin (S/V) |  |
| 0485 | Heatran |  | Mega |
| 0491 | Darkrai | Base (Z-A) | Mega |

### Unova

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0495 | Snivy | Base (S/V) |  |
| 0496 | Servine | Base (S/V) |  |
| 0497 | Serperior | Base (S/V) |  |
| 0498 | Tepig | Base (Z-A) |  |
| 0499 | Pignite | Base (Z-A) |  |
| 0500 | Emboar | Base (Z-A) | Mega |
| 0501 | Oshawott | Base (S/V) |  |
| 0502 | Dewott | Base (S/V) |  |
| 0503 | Samurott | Base, Hisuian (S/V) |  |
| 0522 | Blitzle | Base (S/V) |  |
| 0523 | Zebstrika | Base (S/V) |  |
| 0530 | Excadrill |  | Mega |
| 0531 | Audino |  | Mega |
| 0540 | Sewaddle | Base (S/V) |  |
| 0541 | Swadloon | Base (S/V) |  |
| 0542 | Leavanny | Base (S/V) |  |
| 0545 | Scolipede |  | Mega |
| 0550 | Basculin | White-Striped (S/V) |  |
| 0560 | Scrafty |  | Mega |
| 0571 | Zoroark | Hisuian (S/V) |  |
| 0602 | Tynamo | Base (Z-A) |  |
| 0603 | Eelektrik | Base (Z-A) |  |
| 0604 | Eelektross | Base (Z-A) | Mega |
| 0609 | Chandelure |  | Mega |
| 0623 | Golurk |  | Mega |

### Kalos

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0650 | Chespin | Base (Z-A) |  |
| 0651 | Quilladin | Base (Z-A) |  |
| 0652 | Chesnaught | Base (Z-A) | Mega |
| 0653 | Fennekin | Base (Z-A) |  |
| 0654 | Braixen | Base (Z-A) |  |
| 0655 | Delphox | Base (Z-A) | Mega |
| 0656 | Froakie | Base (Z-A) |  |
| 0657 | Frogadier | Base (Z-A) |  |
| 0658 | Greninja | Base (Z-A) | Mega |
| 0664 | Scatterbug | Icy Snow Pattern, Polar Pattern, Tundra Pattern, Continental Pattern, Garden Pattern, Elegant Pattern, Meadow Pattern, Modern Pattern, Marine Pattern, Archipelago Pattern, High Plains Pattern, Sandstorm Pattern, River Pattern, Monsoon Pattern, Savanna Pattern, Sun Pattern, Ocean Pattern, Jungle Pattern, Fancy Pattern, Poké Ball Pattern (Z-A) |  |
| 0665 | Spewpa | Icy Snow Pattern, Polar Pattern, Tundra Pattern, Continental Pattern, Garden Pattern, Elegant Pattern, Meadow Pattern, Modern Pattern, Marine Pattern, Archipelago Pattern, High Plains Pattern, Sandstorm Pattern, River Pattern, Monsoon Pattern, Savanna Pattern, Sun Pattern, Ocean Pattern, Jungle Pattern, Fancy Pattern, Poké Ball Pattern (Z-A) |  |
| 0666 | Vivillon | Icy Snow Pattern, Polar Pattern, Tundra Pattern, Continental Pattern, Garden Pattern, Elegant Pattern, Meadow Pattern, Modern Pattern, Marine Pattern, Archipelago Pattern, High Plains Pattern, Sandstorm Pattern, River Pattern, Monsoon Pattern, Savanna Pattern, Sun Pattern, Ocean Pattern, Jungle Pattern, Fancy Pattern, Poké Ball Pattern (Z-A) |  |
| 0667 | Litleo | Base (Z-A) |  |
| 0668 | Pyroar | Base (Z-A) | Mega |
| 0669 | Flabébé | Red Flower, Yellow Flower, Orange Flower, Blue Flower, White Flower (Z-A) |  |
| 0670 | Floette | Red Flower, Yellow Flower, Orange Flower, Blue Flower, White Flower, Eternal Flower (Z-A) | Mega (Eternal Flower) |
| 0671 | Florges | Red Flower, Yellow Flower, Orange Flower, Blue Flower, White Flower (Z-A) |  |
| 0672 | Skiddo | Base (Z-A) |  |
| 0673 | Gogoat | Base (Z-A) |  |
| 0678 | Meowstic |  | Mega (Male), Mega (Female) |
| 0687 | Malamar |  | Mega |
| 0689 | Barbaracle |  | Mega |
| 0691 | Dragalge |  | Mega |
| 0701 | Hawlucha |  | Mega |
| 0705 | Sliggoo | Hisuian (S/V) |  |
| 0706 | Goodra | Hisuian (S/V) |  |
| 0718 | Zygarde |  | Mega |
| 0719 | Diancie |  | Mega |
| 0720 | Hoopa | Confined (Z-A)<br>Unbound (S/V) |  |

### Alola

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0724 | Decidueye | Hisuian (S/V) |  |
| 0731 | Pikipek | Base (S/V) |  |
| 0732 | Trumbeak | Base (S/V) |  |
| 0733 | Toucannon | Base (S/V) |  |
| 0734 | Yungoos | Base (S/V) |  |
| 0735 | Gumshoos | Base (S/V) |  |
| 0739 | Crabrawler | Base (Z-A) |  |
| 0740 | Crabominable | Base (Z-A) | Mega |
| 0741 | Oricorio | Baile Style, Pom-Pom Style, Pa’u Style, Sensu Style (S/V) |  |
| 0768 | Golisopod |  | Mega |
| 0774 | Minior | Red Meteor, Orange Meteor, Yellow Meteor, Green Meteor, Blue Meteor, Indigo Meteor, Violet Meteor, Red Core, Orange Core, Yellow Core, Green Core, Blue Core, Indigo Core, Violet Core (S/V) |  |
| 0775 | Komala | Base (S/V) |  |
| 0779 | Bruxish | Base (S/V) |  |
| 0780 | Drampa |  | Mega |
| 0801 | Magearna |  | Mega (Standard Color), Mega (Original Color) |
| 0807 | Zeraora |  | Mega |

### Galar

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0870 | Falinks |  | Mega |

### Hisui

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0901 | Ursaluna | Base (S/V) |  |
| 0902 | Basculegion | Male, Female (S/V) |  |
| 0904 | Overqwil | Base (S/V) |  |
| 0905 | Enamorus | Incarnate Forme, Therian Forme (S/V) |  |

### Paldea

| No. | Pokemon | Regular forms and donors | Mega forms |
| --- | --- | --- | --- |
| 0979 | Annihilape | Base (S/V) |  |
| 0981 | Farigiraf | Base (S/V) |  |
| 0983 | Kingambit | Base (S/V) |  |
| 0984 | Great Tusk | Base (S/V) |  |
| 0985 | Scream Tail | Base (S/V) |  |
| 0986 | Brute Bonnet | Base (S/V) |  |
| 0987 | Flutter Mane | Base (S/V) |  |
| 0988 | Slither Wing | Base (S/V) |  |
| 0989 | Sandy Shocks | Base (S/V) |  |
| 0990 | Iron Treads | Base (S/V) |  |
| 0991 | Iron Bundle | Base (S/V) |  |
| 0992 | Iron Hands | Base (S/V) |  |
| 0993 | Iron Jugulis | Base (S/V) |  |
| 0994 | Iron Moth | Base (S/V) |  |
| 0995 | Iron Thorns | Base (S/V) |  |
| 0996 | Frigibax | Base (Z-A) |  |
| 0997 | Arctibax | Base (Z-A) |  |
| 0998 | Baxcalibur | Base (Z-A) | Mega |
| 1000 | Gholdengo | Base (Z-A) |  |
| 1001 | Wo-Chien | Base (S/V) |  |
| 1002 | Chien-Pao | Base (S/V) |  |
| 1003 | Ting-Lu | Base (S/V) |  |
| 1004 | Chi-Yu | Base (S/V) |  |
| 1005 | Roaring Moon | Base (S/V) |  |
| 1006 | Iron Valiant | Base (S/V) |  |
| 1007 | Koraidon | Base (S/V) |  |
| 1008 | Miraidon | Base (S/V) |  |
| 1009 | Walking Wake | Base (S/V) |  |
| 1010 | Iron Leaves | Base (S/V) |  |
| 1018 | Archaludon | Base (S/V) |  |
| 1020 | Gouging Fire | Base (S/V) |  |
| 1021 | Raging Bolt | Base (S/V) |  |
| 1022 | Iron Boulder | Base (S/V) |  |
| 1023 | Iron Crown | Base (S/V) |  |

The conversions include models, textures, supported animations and facial channels, cries, party icons, gameplay defaults, Camp resources, and ordinary Dynamax resources. Gholdengo is independent; Gimmighoul is not included. Mega Baxcalibur uses the Z-A donor, like the other Mega forms. Enable a Mega or Primal form to assign that form directly where the destination editor supports it. Applicable Mega restorations also provide Mega Stone item records.

KM Editor uses your donor files. Froakie can briefly show blank eyes during battle entry before returning to its normal appearance.

## Native Evolution Alternatives

When a donor evolution condition cannot run in Sword and Shield, these restorations use native level conditions: Girafarig evolves into Farigiraf at level 32, Bisharp into Kingambit at level 60, and Duraludon into Archaludon at level 40. Frigibax and Arctibax retain their level 35 and 54 evolutions. The target must be enabled. Other native parent routes and compatible custom changes remain intact.

## Individual Selection And References

Species retain their original IDs. Selecting Piplup does not require Prinplup or Empoleon. Default evolution links are suspended while their target is absent; breeding defaults are suspended while the required hatch species is absent. Compatible defaults return when those dependencies are enabled. Custom edits and external assignments retain their own ownership.

The supported Pokemon, trainer, encounter, gift, trade, rental, raid, and other dependent editors use the effective restoration selection. Stage the restoration before choosing it as a dependency elsewhere. Mode specific restrictions still apply. Merely setting a presence field is not a substitute for the required assets.

For example, prepare and stage Piplup, then assign it to a trainer and review the combined changes. To remove it later, first clear that trainer reference and any other reported references. A removal cannot leave a team pointing at missing resources.

## Update Assets Without Removing References

Choose **Update Asset** when a newer revision is available for an owned restoration, or when a supported Pokemon is marked **Installed outside KM Editor**. The action prepares current assets and creates an update draft for Stage, Review, and Apply. Existing encounter, trainer, and other editor assignments stay in place. An owned Pokemon keeps its enabled or disabled state.

The update compares previous prepared defaults, current owned content, and newly prepared defaults. Unchanged personal fields and learnsets receive the newer defaults. Customized stats, individual compatibility flags, edited learnsets, and compatible independent gameplay or icon edits remain authored changes. Compatible model archives preserve independent member edits; conflicting members, changed customized graph structures, and incompatible loose model overrides stop the update instead of silently dropping them.

For example, updating an Oshawott model does not require removing Oshawott from a wild encounter first. A custom Attack stat remains custom, while an unchanged default learnset can receive a newer supported default. If the update conflicts with a custom model member, resolve that conflict before applying.

If you installed Mareep, Flaaffy, Ampharos, Spoink, or Grumpig before 2.6.10, use **Update Asset** on each affected Pokemon to take the corrected models. Review and Apply the updates with your existing gameplay edits and assignments in place.

In 2.7.1, **Girafarig**, **Mega Hawlucha**, and **Mega Malamar** have newer asset revisions. Use Update Asset, Stage, Review, and Apply to take those changes without removing their assignments. Girafarig gains compatible Farigiraf evolution defaults; the Mega updates include model and motion corrections. Model and camera fixes preserve authored world size rather than shrinking models to avoid every possible clip.

In 2.7.2, choose **Update Asset** for an existing Mega Baxcalibur restoration to take the corrected display and Baxcaliburite support while preserving compatible customizations, assignments, and enabled state.

For an installation detected outside KM Editor, the reviewed plan shows the external files it can replace or remove to install the selected Pokemon as a managed restoration. Inspect the plan before applying. Shared resources are checked for other owners, and ambiguous or conflicting resources can block the update.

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

If enabling Mega Beedrill failed with a form egg mapping diagnostic, refresh and stage it again in the current version. When an older `tamagowaza_0015.bin` points to the base species, Apply writes the assigned Mega form pointer and preserves the existing egg moves. The same workflow repairs older mappings when you enable or reenable affected forms and accepts mappings that were already corrected. You can leave the existing egg move file in place.

Definitions, prepared defaults, current output, and customizations are distinct layers. [3D Model Editor](3D-Model-Editor) can preview enabled restored models and edit their supported textures and materials. Its original/reset source is the converted restoration default, since no complete native model exists for that slot. Model revisions remain associated with the species so removal can retire them safely. Use the reviewed Update Asset workflow for supported external installations.

Unsupported donor moves are omitted from learnsets, egg moves, and machine compatibility, using Sword and Shield's native move usability rules. Their IDs are reported during preparation. Compatible ability slots are retained. An unsupported slot uses another compatible ability belonging to that same donor species and form, preferring normal slots before the hidden slot. If none qualifies, preparation stops. The converter does not invent a different species' ability. Registered custom ability profiles use the existing guarded ability runtime and import their supported donor slots and localized text. This does not restore missing move handlers or Booster Energy.

Donor conversions audit gender resources. The supported Meganium conversion includes its distinct female model. Other distinct gender resources require their own supported conversion rather than silently substituting a different model.

Current preparations include detailed bounded textures, neutral ordinary material response, dedicated static party miniatures, and separate field and battle idle behavior. Specialized eyes and flames use species specific adapters. Saved prepared packages retain their original bytes until an explicit update regenerates them.

Some regular forms with separate female models used the same archive name as their Mega form in older projects. When you enable the other form, KM Editor assigns separate archives and keeps compatible customizations on their original form. This covers Camerupt, Houndoom, Medicham, Meganium, Pyroar, and Staraptor.

## Model Memory And Executable Compatibility

Applying an enabled restoration, including a fresh installation, automatically installs the guarded model memory support required by large model collections on Sword and Shield 1.3.2. An enabled Update Asset operation also installs it. Project Setup already supplies the Base ExeFS path; there is no separate patch selector. Updating a disabled restoration leaves it disabled and does not activate this support on its own.

The model patch owns a complete validated budget tuple, not arbitrary executable bytes. Supported KM Editor ExeFS features preserve it through installation and removal, and it preserves those features in either order. This includes the supported sound budgets and native gameplay scaffold. For example, installing Fashion Unlock before a restoration and later uninstalling Fashion Unlock keeps the model budgets intact. Partial tuples, unsupported builds, or conflicting edits to owned ranges block the operation. Replacing the entire `exefs/main` outside KM Editor can discard existing patches; this is not a guarantee for arbitrary third-party editors.

Ordinary data browsing reads restoration gameplay projections and metadata without opening every model package. Asset preparation and resource operations validate the selected resources when needed.

## Sound Memory And Existing Installations

Reviewed restoration Apply installs the required sound memory changes for the supported Sword and Shield 1.3.2 executable. The complete changes raise the resident sound pool and its parent/global budgets; increasing only the pool is not equivalent. Disable older standalone sound memory patches rather than stacking them over the integrated output.

Use Update Asset and the normal Stage, Review, and Apply workflow to refresh an older owned restoration without removing its assignments. Copied supported output keeps the model dependencies needed by reviewed Apply; unknown ownership and conflicting external changes still require resolution.

Large batches automatically use a larger sound memory allocation when their combined sound bank requires it. For missing footsteps or pokemon cries in a large existing Sword 1.3.2 restoration, choose **Check Audio**, then review and apply the repair in **Changes**. It retains the current sound bank and compatible executable patches.

### Repair An Existing Restoration

Choose **Check Integrity**. Review the offered repairs in **Changes**, then choose **Apply**. On Sword and Shield 1.3.2, **Pokédex and Town Map memory** can raise the shared scene pool to 54 MiB to fix crashes opening the Town Map. **Pokémon Center recovery** adds missing healing data and centers sprites that still use the older generated placement. The centering repair preserves custom positions and the original healing animation.

Check Integrity uses the existing restoration data and original Base ExeFS. Fresh restorations and **Update Asset** include the repairs when applicable. You can apply staged [Royal Gift or Mystery Gift repairs](Royal-Gift-and-Mystery-Gift#repair-an-existing-receiver) in the same review.

## Keeping edits when a form moves

For example, restore Mega Raichu, change Alolan Raichu's learnset, and then restore Hisuian Zoroark. The editor keeps the edited learnset. You can also stage form edits, additions, and removals in one review.

Adding a form can move an existing form to another row. The active copy supplies its stats, learnset, evolutions, and egg moves when the files match the recorded output. The editor records a checksum for an already edited original row. Removing the last restoration that needs the extra rows moves verified edits back to the original location.

If both copies have different edits and the editor cannot verify which one to replace, it keeps both and blocks the operation. Check the resource, species, form, and row numbers in the conflict report before continuing. Occupied rows, missing files, and unexpected changes also require review.

## Recovery And Limits

You can stage all 423 prepared entries in one batch and review and apply them together. Larger batches can take longer to stage, review, and write.

Review checks the current source and output again. Changed sources, unresolved references, ambiguous external edits, or conflicting resource ownership can block Apply. Resolve the reported conflict and review again. Donor relocation does not erase readable installed output, but rebuilding assets needs the required donor files. [Output Safety And Recovery](Output-Safety-And-Recovery) explains checkpoints and interrupted writes.

Related: [Pokemon Editor](Pokemon-Editor), [3D Model Editor](3D-Model-Editor), [Sound Studio](Sound-Studio), and [Changes and Apply](Changes-and-Apply).
