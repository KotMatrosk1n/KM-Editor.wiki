# Legends Z-A Pokemon Editor

Pokemon Editor covers personal data, forms, evolutions, learnsets, and supported move compatibility. It shows every real personal row, including Pokemon not currently marked present; the empty None row is hidden.

## Typical Workflow

1. Open **Pokemon**, search by name or ID, and select the exact species and form row.
2. Choose **Start Editing**.
3. Edit personal fields, an evolution row, the learnset, compatibility, or the Alpha Move block.
4. Save the local drafts, then inspect every Pokemon owner in **Changes**.
5. Apply the reviewed output and reopen the same species and form to confirm the effective result.

The selected screen brings several storage owners together, but KM Editor keeps their write boundaries explicit:

```mermaid
flowchart TD
    A["Selected species and form"] --> B["Personal fields and yields"]
    A --> C["Evolution vector"]
    A --> D["Level-up learnset"]
    A --> E["Move compatibility"]
    A --> F["Separate Alpha Move mapping"]
    A --> G["Pokédex placement mapping"]
    B --> H["Reviewed Pokemon session"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

Some combinations must be applied separately when one change would invalidate another owner's identity or option set. The editor reports those boundaries before writing.

## What You Can Edit

* base stats, types, abilities, catch rate, gender, growth, friendship, and yields;
* height, weight, model, hatch, form, regional Pokedex, and present state fields;
* evolution rows with mapped methods and arguments;
* level up learnsets;
* supported move compatibility, including machine compatibility matched by move ID;
* verified Alpha Moves for existing species and form mappings.

Other Z-A editors offer only species marked present. If a Pokemon appears here but not in a trainer or encounter picker, check its present state.

Blank TM162 through TM201 projections do not appear in machine compatibility. Assign a nonzero move in Items, apply, and reload before the physical TM can be enabled or disabled here. Pokemon compatibility never materializes an unused TM slot, and a foreign high-numbered TM remains ordinary source data.

**Enable All**, **Disable All**, and **Restore Vanilla** apply to the eligible compatibility group, including entries hidden by search. These remain draft changes until staged; Cancel discards them and failed staging preserves the input. Enabling multiple new moves reserves separate positions and grows the compatibility list when needed, preserving existing entries and other Pokemon fields.

## Gender

The Gender field distinguishes Always male, Always female, Genderless, and mixed ratios. A mixed option shows the percentage the game stores. For example, an 88% male / 12% female choice uses the game's native 12% female ratio. Select the exact species and form before editing.

## EXP And EV Yields

Z-A stores Base EXP as a calculated value plus a signed addend:

`Base EXP = ceil(Base Stat Total * (1 + 3 * Evolution Stage) / 20) + stored addend`

The addend must fit a signed 16-bit value. That is why the allowed Base EXP range can change after you draft base stats or Evolution Stage. KM Editor projects the final row first, calculates the exact encodable range, and blocks a value that the stored addend cannot represent.

The toolbar bulk actions stage one Pokemon-domain operation across every real loaded row:

* **Remove EXP Yield** sets every encodable Base EXP yield to 0.
* **Restore EXP Yield** copies each verified vanilla Base EXP value back to the matching species and form.
* **Remove EV Yield** sets all six EV yield stats to 0 on every row.
* **Restore EV Yield** copies all six verified vanilla EV yield stats back to each matching row.

Restore verifies row count plus species and form identity. Apply or discard Form changes before staging a vanilla yield restore so the base values cannot be rebound to a different form. These actions overwrite custom values in their owned fields after apply; they are not a toggle that remembers the previous modded values.

## Alpha Size

The Alpha Size group edits native model scale multipliers, shows ordinary midpoint and original alpha values, identifies shared form or gender resources, and offers Restore Vanilla. Manual input accepts two decimal places. A value such as `2.60x` is a native scale, not 260 percent of every Pokemon's ordinary size. `1.00x` is the authored model scale; ordinary midpoint can differ from the original alpha default.

For example, select the exact form, enter `2.60x`, stage, and inspect the size resource in Changes. Reopen after Apply to check the stored result. Restore Vanilla returns the exact original float32 value, even if it has more precision than manual input displays. The same resource can affect other listed forms or genders.

Values must be positive, finite and encodable as float32. There is no established universal gameplay safe maximum. Missing required size fields are inserted automatically for supported forms that did not enlarge by default, including 53 form entries in the current data. This writes RomFS resources and does not require an executable patch. Alpha Size changes do not repair inactive wild AI; see [Behavior](Legends-Z-A-Behavior-Editor).

## Alpha Moves

Supported species and forms show the **Current** and **Vanilla** Alpha Move values. Choose **Start Editing** to enable the safe move selector or **Restore Vanilla**, then use the normal Stage, Review, and Apply flow.

Choices are limited to verified physical TMs that each matching personal row can learn and that have verified Plus Move runtime data. Missing or unverified mappings remain visible and read only. KM Editor patches existing assignments and does not invent new Alpha Move rows.

Alpha Moves use a separate ordered species-and-form mapping. Only the first exact runtime mapping is writable; later duplicate mappings remain unchanged.

An Alpha Move can share a reviewed Pokemon session with ordinary Pokemon fields when validation accepts the combination. A form change, conflicting TM compatibility change, or Pokédex placement change must be applied separately from the affected Alpha Move. Alpha Move work cannot share a session with Items, Moves, or another editor domain.

## Pokédex Placement

Pokemon marked present and assigned to the Regular or Hyperspace Pokédex show a **Pokédex Placement** control. The verified stock mapping contains 364 active species: 232 in the Regular Pokédex and 132 in the Hyperspace Pokédex. Other personal rows do not occupy either Pokédex. Choose an occupied destination slot and stage a swap.

A swap within one Pokédex exchanges the two displayed numbers. A swap between Pokédexes exchanges the numbers and each species' Regular or Hyperspace membership. Every present form of a species receives the same placement.

Only occupied slots can be swapped. The complete placement must still cover every present species exactly once, keep both Pokédexes contiguous, and give every slot one owner. Repeated swaps compose into one pending mapping, and returning the mapping to its source state removes the pending placement change.

Placement writes the Pokemon personal data and Pokédex contents data as one reviewed batch. **Present In Game** changes must be applied separately from a placement swap, and marking a new species present does not add it to either Pokédex automatically. Malformed or unsupported Pokédex contents disable only the placement control so ordinary Pokemon fields remain available.

Use [[Dex Layout|Legends-Z-A-Dex-Layout]] when you want to move one species to an exact number, shift the entries between, or resize the Regular and Hyperspace Pokédexes. The Pokemon Editor control remains the faster pairwise Swap for two occupied slots and can stay in an ordinary Pokemon edit session.

## Evolution Items

Items already used by evolution routes remain available even when their metadata lacks an evolution flag. The selector uses the selected game text names in every interface language, and the row summary and selector resolve the same item ID.

Held item evolution methods use ordinary held item choices. Direct use methods use active item IDs and names from the Items Editor. The row and pending change display the assigned item, not the internal mapping value.

A new direct use item must first be enabled as an evolution item in [[Items Editor|Legends-Z-A-Items-Editor]]. Existing mappings are reused; new ones are allocated only after validation proves a safe slot. If the active project's capacity is unavailable or malformed, KM Editor blocks the write rather than guessing.

## Evolution Rows

Selecting an existing evolution row opens its complete Method, Argument, Species, Form, and Level state. **Save Row** corrects that row in its existing physical slot; moving or removing the row remains a separate action.

Validation evaluates the final row as a unit. A method can change which argument choices are legal, a species change can change the allowed forms, and the level must remain valid for the selected method. Returning every field to the source state clears the local row draft instead of staging a no-op.

For example, correcting only the target form still rechecks the current method, argument, target species, level, and slot. This prevents a previously hidden invalid field from being preserved merely because it was not the field you clicked.

## Learnsets And Reordering

You can edit, add, remove, and reorder level-up learnset rows. Dragging starts from the dedicated grip; the up and down buttons provide the same ordered operation for keyboard or touch use.

Reordering moves the move IDs while each physical slot keeps its stored level and mastery metadata. If slot 1 is Lv. 5 Move A and slot 2 is Lv. 10 Move B, moving Move B above Move A produces Lv. 5 Move B followed by Lv. 10 Move A. It does not carry the Lv. 10 value upward with Move B.

```mermaid
flowchart LR
    A["Before: Lv. 5 Move A"] --> C["Move IDs reordered"]
    B["Before: Lv. 10 Move B"] --> C
    C --> D["After: Lv. 5 Move B"]
    C --> E["After: Lv. 10 Move A"]
```

This matches the game's slot-based level ladder. The Z-A writer preserves each slot's packed level and mastery value while changing only the requested move order. Structural edits are staged in order, so several moves in one draft are not collapsed into one ambiguous same-slot replacement.

## Safe Writing And Recovery

When the current layout has room, KM Editor patches the existing record in place so unrelated bytes and neighboring rows stay unchanged. When an evolution, learnset, or compatibility vector must grow, the writer rebuilds the required structure while preserving other mapped and unmapped vectors and untouched fields.

Older malformed Pokemon Data output can produce implausible Pokedex numbers or damaged personal rows. When KM Editor can prove a safe recovery from clean base data, it loads recovered values, shows a warning, and writes the corrected structure with the next reviewed Pokemon Data apply. Existing custom evolutions and present state choices are preserved. If the base comparison is missing or ambiguous, recovery fails closed.

Egg and reminder compatibility are not exposed for arbitrary insertion through the machine controls.

See also: [[Dex Layout|Legends-Z-A-Dex-Layout]], [[Items Editor|Legends-Z-A-Items-Editor]], [[Changes and Apply]], [[Settings]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].

## Evolution Moves

Learnset level **0** identifies a move learned on evolution. Enter 0 to set an evolution move; the writer converts it to the game's native marker. Ordinary level and mastery data remain independent, and adding or editing a row uses the same convention.

Use the **Relearn** checkbox on existing rows or Add Row to identify and set reminder moves. While checked, the ordinary level input is hidden and the writer stores native marker 254. Unchecking restores the previous entered level; an originally relearn row defaults to 1 when first unchecked. Evolution uses native marker 253 but is displayed and entered as 0. Mastery level is separate and preserved.
