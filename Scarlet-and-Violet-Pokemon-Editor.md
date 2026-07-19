# Scarlet And Violet Pokemon Editor

The Pokemon Editor changes personal data, evolutions, learnsets, and machine compatibility for Scarlet and Violet. Its primary personal data source is:

`avalon/data/personal_array.bin`

The list omits internal or nonpresent personal rows that are not useful as editable species entries.

## Personal Data

Mapped fields include:

* Base stats, types, abilities, growth rate, catch rate, and base friendship.
* Base experience, EV yields, gender ratio, hatch cycles, evolution stage, and egg groups.
* Form, model, color, height, weight, present-in-game state, and Paldea, Kitakami, or Blueberry Pokedex indexes.

Base experience is shown as the final Base EXP value even though the source stores part of it as a signed addend. KM Editor performs that conversion in both directions so the value entered in the editor is the value users expect to reason about.

## Evolutions

Evolution rows can be added, updated, or removed. Each row carries its method, target species, target form, level, and method argument. Use Item methods resolve their argument through:

`world/data/battle/plib_item_conversion/plib_item_conversion_array.bin`

This conversion is why the editor displays the assigned item ID and name instead of treating the argument as a direct item index. Items marked as evolution items in the [[Items Editor|Scarlet-and-Violet-Items-Editor]] are kept synchronized with that conversion data when output is built.

Default and custom evolution rows use the same item resolution path. An argument that cannot be resolved remains visible as a numeric value rather than being guessed as an unrelated item.

## Learnsets And Compatibility

Level-up move rows can also be added, updated, or removed. Machine compatibility choices use the real Scarlet and Violet machine item mapping rather than assuming every item or move has a machine slot.

Removing or changing a compatibility entry updates the underlying vector safely. Unrelated entries and unknown row data are preserved.

## Stage And Output

Staging adds field level changes in [[Changes and Apply]]. Evolution item changes may target both personal data and the item conversion table, so review all listed target files before applying.

Standalone output writes loose files and updates the Scarlet and Violet archive descriptor. Trinity Mod Manager and Trinity Bypass output follow their own descriptor rules described in [[Scarlet And Violet Overview|Scarlet-and-Violet-Overview]].

## Boundaries

* The editor changes mapped data rows. It does not rewrite unrelated scripts that may impose additional behavior.
* Source and layer labels matter. Existing output can override the Base RomFS version of the same file.
* Keep species, form, evolution method, and argument values internally consistent. Validation catches mapped range and reference errors but cannot prove every custom gameplay design.
* Use [[Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Wild Encounters|Scarlet-and-Violet-Wild-Encounters-Editor]], or [[Tera Raids|Scarlet-and-Violet-Tera-Raids-Editor]] for encounter specific Pokemon.
