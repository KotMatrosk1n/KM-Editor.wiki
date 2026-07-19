# Scarlet And Violet Moves Editor

The Moves Editor changes battle behavior stored in:

`avalon/data/waza_array.bin`

It uses Scarlet and Violet move records directly. Move names and descriptions are separate text data and are not rewritten by changing a move here.

## Editable Move Data

Mapped fields include:

* Type, category, power, accuracy, PP, priority, and critical stage.
* Target selection and minimum or maximum hit counts.
* Status, status chance, status duration, flinch, and effect sequence values.
* Recoil, drain, and healing behavior.
* Up to three stat change entries.
* Battle behavior flags such as contact, Protect interaction, reflection, sound, dance, slicing, and wind.

The list shows source layer and raw ID beside resolved labels so custom records remain traceable.

## Values That Need Special Care

Scarlet and Violet store `-1` in unused signed stat selector slots. KM Editor preserves that sentinel instead of converting it to an unrelated stat. If a stat change slot is unused, leave its companion amount and chance values consistent with that choice.

The source also contains an `affinity` byte that KM Editor preserves even though it is not exposed as an editable control. Staging one mapped field does not zero unknown or hidden values in the row.

## Stage Behavior

Staging adds only changed fields in [[Changes and Apply]]. Source validation and the output plan run before files are written. Existing loose output takes precedence over the Base RomFS source, so check the layer label if a move does not match the clean game value.

Use this editor for move mechanics. Update related learnsets or trainer moves in their own editors, and update user facing move text separately when a behavior change needs new wording.
