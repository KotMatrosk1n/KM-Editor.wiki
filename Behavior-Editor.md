# Behavior Editor

Behavior is a Sword and Shield editor for the metadata behind visible overworld Pokemon. It connects a species and form to details such as model anchors, collision size, and grass-shake behavior.

## Before You Start

Validate a Sword or Shield project with a writable Output Root. Behavior records are technical and some fields are still intentionally read only.

## How To Use It

1. Open **Editors > Behavior**.
2. Search by Pokemon, form, label, or internal name.
3. Select a record and review its source and current values.
4. Change only the enabled fields, then stage the record.
5. Review and apply the staged edit in [[Changes and Apply]].

## Important Fields

The supported editable fields are species, form, behavior profile, model anchor, hitbox radius, and grass-shake radius. A field can still be disabled for a record whose stored value is an unused default.

Read-only values remain visible because they are useful context. A visible field is not automatically safe to patch.

## Output And Safety

KM Editor stages only changed fields. Range checks run before an edit can be staged, and the source file shown in the inspector is the file that will be represented in the Output Root.

## Common Problems Or Limits

- **A field is read only:** its meaning, storage, or safe range is not confirmed.
- **A change has no visible effect:** another overworld system may own the runtime behavior.
- **The expected form is missing:** confirm that the record exists in the selected game and output layer.

Related: [[Pokemon Editor]], [[Placement Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
