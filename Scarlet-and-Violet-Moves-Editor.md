# Scarlet And Violet Moves Editor

The Moves Editor changes battle behavior stored in:

`avalon/data/waza_array.bin`

It uses Scarlet and Violet move records directly. Move names and descriptions are separate text data and are not rewritten by changing a move here.

For a straightforward change, select a move, confirm its source layer and raw ID, edit the mapped mechanics, and stage it. The writer rebuilds the mapped record while preserving fields that the page does not expose.

## Filter moves

Choose **Filter** in either viewing or editing mode. Select a type, category, target, flag, or hit rule, or set ranges for power, accuracy, PP, and priority. Choose **Apply** in the dialog. To clear the choices, use **Reset filters** and apply again.

**Show only available moves** requires an ID above zero and an enabled `canUseMove` value. Scarlet and Violet mark the empty slot as enabled, so the **Available** count excludes that slot. Your unsaved edits stay in the session even when a filter hides them.

## Editable Move Data

Mapped fields include:

- Type, category, power, accuracy, PP, priority, and critical stage.
- Target selection and minimum or maximum hit counts.
- Status, status chance, status duration, flinch, and effect sequence values.
- Recoil, drain, and healing behavior.
- Up to three stat change entries.
- Battle behavior flags such as contact, Protect interaction, reflection, sound, dance, slicing, and wind.

The list shows source layer and raw ID beside resolved labels so custom records remain traceable.

A mechanical edit does not update every consumer automatically. For example, raising a move's power changes the shared move record, but it does not teach the move to a species, add it to a trainer, or rewrite its description.

## Stat Change Target

**Target** in **Stat Changes** shows who receives all the stat changes in that group. **Hit target(s)** and **User** select common recipients and also change the move's effect behavior. **Effect-defined or scripted** identifies an existing effect-specific value.

## Values That Need Special Care

Scarlet and Violet store `-1` in unused signed stat selector slots. KM Editor preserves that sentinel instead of converting it to an unrelated stat. If a stat change slot is unused, leave its companion amount and chance values consistent with that choice.

The source also contains an `affinity` byte that KM Editor preserves even though it is not exposed as an editable control. Staging one mapped field does not zero unknown or hidden values in the row.

The safe write path is field-aware:

```mermaid
flowchart LR
    A["Current move row"] --> B["Copy mapped and unmapped values"]
    C["Changed fields only"] --> D["Overlay the reviewed values"]
    B --> D
    D --> E["Rebuild the move table"]
    E --> F["Preserve untouched rows and hidden values"]
```

As a concrete example, changing **Power** while all stat-change selectors are unused keeps their `-1` sentinels and preserves `affinity`. It does not synthesize a stat effect merely because the row was rewritten.

## Move Descriptions

The selected move and Game Dump use the same description from the selected game text language. The text table has a separate Stellar Tera Blast entry. The editor matches descriptions by text key so that Silk Trap, Axe Kick, and later moves keep their own descriptions and move IDs.

## Tera Blast

Select Tera Blast to open its separate behavior controls. The seven settings cover type selection, category selection, Stellar power, Stellar effectiveness, and two self stat drops. A live preview explains the resulting behavior. The ordinary move record and the behavior policy have different ownership: normal fields remain in `waza_array.bin`, while the verified behavior changes use `exefs/main`.

For example, choosing the stored move type does not disable the independent Stellar settings. Automatic category compares Attack and Sp. Atk and otherwise uses the move's stored category. See [Tera Blast](Scarlet-and-Violet-Tera-Blast) for exact limits, examples, and mixed RomFS and ExeFS output.

## Stage Behavior

Staging adds only changed fields in [[Changes and Apply]]. Source checks and the output plan run before files are written. Existing loose output takes precedence over the Base RomFS source, so check the layer label if a move does not match the clean game value.

Use this editor for move mechanics. Update related learnsets or trainer moves in their own editors, and update user-facing move text separately when a behavior change needs new wording.
