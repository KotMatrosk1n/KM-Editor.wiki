# Behavior Editor

Behavior is a Sword and Shield editor for the metadata behind visible overworld Pokemon. It connects a species and form to details such as model anchors, collision size, and grass-shake behavior.

For wild temperament, perception and home range in Legends Z-A, use the separate [Legends Z-A Behavior guide](Legends-Z-A-Behavior-Editor). The two games use different resources and controls.

## Before You Start

Validate a Sword or Shield project with a writable Output Root. Behavior records are technical and some fields are still intentionally read only.

## How To Use It

1. Open **Editors > Behavior**.
2. Search by Pokemon, form, label, or internal name.
3. Select a record and review its source and current values.
4. Change only the enabled fields, then stage the record.
5. Review and apply the staged edit in [[Changes and Apply]].

## Example

If a visible overworld Pokemon has a collision area that feels too large, select its exact species and form record, reduce the enabled hitbox-radius field, and stage that one change. Leave model-anchor and grass-shake fields alone unless you also intend to change those systems.

## Important Fields

The supported editable fields are species, form, behavior profile, model anchor, hitbox radius, and grass-shake radius. A field can still be disabled for a record whose stored value is an unused default.

Read-only values remain visible because they are useful context. A visible field is not automatically safe to patch.

Behavior is record-based. The selected species and form identify a stored row, and each enabled control maps to a confirmed field in that row. Staging produces a field-level delta rather than a replacement record, so unchanged metadata keeps its current source value.

## Data Ownership

Behavior rows live in `romfs/bin/field/param/symbol_encount_mons_param/symbol_encount_mons_param.bin`. Species and form are stored as integer identity values, the behavior profile and model anchor are enumerated fields, and the two radius controls are single-precision values.

The file contains many additional numeric, flag, string, and hash fields. Some are labeled as likely model, offset, reaction, or tuning values for inspection, but likely is not the same as writable. Unresolved hashes and unused-default fields remain visible and read only so a row can be identified without expanding the ownership boundary.

## Output And Safety

KM Editor stages only changed fields. Range checks run before an edit can be staged, and the source file shown in the inspector is the file that will be represented in the Output Root.

## Common Problems Or Limits

- **A field is read only:** its meaning, storage, or safe range is not confirmed.
- **A change has no visible effect:** another overworld system may own the runtime behavior.
- **The expected form is missing:** confirm that the record exists in the selected game and output layer.

Related: [[Pokemon Editor]], [[Placement Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
