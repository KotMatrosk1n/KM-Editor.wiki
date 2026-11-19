# Scarlet And Violet Pokemon Editor

The Pokemon Editor changes personal data, evolutions, learnsets, and machine compatibility for Scarlet and Violet. Its primary personal data source is:

`avalon/data/personal_array.bin`

The editable list follows the selected game's present-in-game flag; regional Pokedex membership is not required.

Select a species and form, edit the mapped fields or child rows, then stage the result. The editor can write more than one related table, so use the output plan as the final statement of what the change owns.

## Personal Data

Mapped fields include:

- Base stats, types, abilities, growth rate, catch rate, and base friendship.
- Base experience, EV yields, gender ratio, hatch cycles, evolution stage, and egg groups.
- Form, model, color, height, weight, present-in-game state, and Paldea, Kitakami, or Blueberry Pokedex indexes.

### Base EXP And The Stored Addend

Base experience is shown as the final **Base EXP** value even though the source stores a signed addend. The conversion is:

```text
formula base = ceil(base stat total * (1 + 3 * evolution stage) / 20)
displayed Base EXP = formula base + signed addend
```

When you enter a Base EXP value, KM Editor solves for the signed addend and checks that it fits the stored range. If Base EXP is staged alongside base stats or evolution stage, the encoded addend is calculated against the final reviewed row.

## Evolutions

Item choices also retain items already used by an evolution route when their metadata lacks an evolution flag. Names come from the selected game text, independently of the interface language. For example, Auspicious Armor and Malicious Armor keep their actual names when the interface is Spanish.

Evolution rows can be added, updated, or removed. Each row carries its method, target species, target form, level, and method argument. Use Item methods resolve their argument through:

`world/data/battle/plib_item_conversion/plib_item_conversion_array.bin`

This conversion is why the editor displays the assigned item ID and name instead of treating the argument as a direct item index. Items marked as evolution items in the [[Items Editor|Scarlet-and-Violet-Items-Editor]] are kept synchronized with that conversion data when output is built.

```mermaid
flowchart LR
    A["Evolution row"] --> B{"Method"}
    B -->|Level or another direct method| C["Interpret the mapped argument for that method"]
    B -->|Use Item| D["Resolve internal parameter through conversion table"]
    D --> E["Item ID and name"]
    C --> F["Target species and form"]
    E --> F
```

Default and custom evolution rows use the same item resolution path. An argument that cannot be resolved remains visible as a numeric value rather than being guessed as an unrelated item.

Held Item evolution methods use ordinary held item choices. The conversion-table translation applies to direct Use Item methods; it is not a universal remapping for every item-based condition.

For a custom Use Item evolution, first make the chosen item eligible in the Items Editor. Then return here, select it by name, and review every target file. A Pokemon row without its matching conversion assignment is incomplete.

## Learnsets And Compatibility

Level-up move rows can also be added, updated, or removed. Machine compatibility choices use the real Scarlet and Violet machine item mapping rather than assuming every item or move has a machine slot.

Use the learnset copy and paste actions to replace a compatible destination's entire level-up learnset. Paste stays in the destination draft until Stage and displays the moves in level order.

Removing or changing a compatibility entry updates the underlying vector safely. Unrelated entries and unknown row data are preserved.

**Enable All**, **Disable All**, and **Restore Vanilla** apply to the eligible compatibility group, including entries hidden by search. Changes stay in the local draft until staged. Cancel discards the draft, while a failed stage preserves it for correction.

Machine numbers come from the resolved machine item catalog and localized TM item names. In **TR/TM/HM/Egg Moves**, select the **TM Moves** group to see both enabled and disabled choices. For example, select Bulbasaur, find **TM125 Flamethrower** (**TM125 Lanzallamas** with Spanish game text), and enable it before staging.

## Material Drops

Use the Pokemon editor to change the material item or its count for a species with an existing drop row. All forms of the species share that row in `romfs/world/data/item/dropitemdata/dropitemdata_array.bin`.

Choose **Material Drop Count** next to **Remove EXP Yield** to enter a count from 0 through 127. This stages the count for each species whose current item, rate, and count are all positive. The item and rate stay as configured. For example, choosing 3 makes each affected species award three of its existing material when the drop occurs. Choosing 0 disables the affected drops. Species with empty or disabled drops are skipped.

## Global Yield Actions

The Pokemon page also provides reviewed batch actions:

| Action | Staged result |
| --- | --- |
| **Remove EXP Yield** | Sets every editable Pokemon Base EXP yield to `0` |
| **Restore EXP Yield** | Copies every Pokemon Base EXP yield from clean personal data |
| **Remove EV Yield** | Sets all six EV yield fields to `0` for every editable Pokemon |
| **Restore EV Yield** | Copies all six EV yield fields from clean personal data |

Each action creates a normal Pokemon pending change and writes nothing until review and apply. Restore is a full vanilla restore for that yield family, so it replaces custom yield values already staged or present in the active output.

## Stage And Output

Staging adds field level changes in [[Changes and Apply]]. Evolution item changes may target both personal data and the item conversion table, so review all listed target files before applying.

Standalone output writes loose files and updates the Scarlet and Violet archive descriptor. Trinity Mod Manager and Trinity Bypass output follow their own descriptor rules described in [[Scarlet And Violet Overview|Scarlet-and-Violet-Overview]].

## Boundaries

- The editor changes mapped data rows. It does not rewrite unrelated scripts that may impose additional behavior.
- Source and layer labels matter. Existing output can override the Base RomFS version of the same file.
- The visible list follows the Scarlet and Violet present flag, not only regional Pokedex membership. Transferable or expansion Pokemon can therefore appear without a regional index.
- Keep species, form, evolution method, and argument values internally consistent. Review catches mapped range and reference errors but cannot prove every custom gameplay design.
- Machine compatibility is the supported editable compatibility group. Empty non-machine compatibility groups are not an invitation to insert arbitrary entries.
- Use [[Static Encounters|Scarlet-and-Violet-Static-Encounters-Editor]], [[Wild Encounters|Scarlet-and-Violet-Wild-Encounters-Editor]], or [[Tera Raids|Scarlet-and-Violet-Tera-Raids-Editor]] for encounter-specific Pokemon.

## Evolution Moves

Learnset level **0** identifies a move learned on evolution. Enter 0 to set an evolution move; the writer converts it to the game's native marker while preserving unrelated row data. Adding or editing a row uses the same convention.
