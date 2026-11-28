# Behavior Editor

Behavior is a Sword and Shield editor for the metadata behind visible overworld pokemon. It connects a species and form to settings such as field AI, effect attachment, collision, position offsets, and follower behavior.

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

To reduce the encounter collider for a visible overworld pokemon, select the active row for its exact species and form, reduce **Base Encounter Radius**, and stage the change. A zero radius uses the actor default, and field AI can still adjust the resulting radius.

## Important Fields

Editable groups include species and form, default AI profile and timing, effect attachment and scale, encounter and touch collider dimensions and offsets, ground, sky, and water offsets, and follower settings.

**Follower Model Scale (%)** is the scale used by the follower profile. For example, 145 means 145 percent of the base model scale. Zero uses the base scale. This is the field older versions labeled **Grass Shake Radius**.

The game uses the first row that matches the exact species and form. The editor identifies the active record when multiple rows share that key. Each enabled control updates its mapped field on the selected row, preserving the other stored values.

## Data Ownership

Behavior rows live in `romfs/bin/field/param/symbol_encount_mons_param/symbol_encount_mons_param.bin`. Species and form are integer lookup keys. The AI profile and effect attachment node are stored as names, and the collider radii and offsets use single precision values.

Unresolved hashes, raw values, and fields that the shipped AI leaves unused remain visible and read only.

## Output And Safety

KM Editor stages only changed fields. Range checks run before an edit can be staged, and the source file shown in the inspector is the file that will be represented in the Output Root.

When an older project has a compatible Behavior archive with missing strings, the editor can recover the strings using the exact clean base archive and show a recovery diagnostic. Review the records and apply a Behavior edit through **Changes** to write the recovered archive to the Output Root.

## Common Problems Or Limits

- **A field is read only:** its meaning, storage, or safe range is not confirmed.
- **A change has no visible effect:** another overworld system may own the runtime behavior.
- **The expected form is missing:** confirm that the record exists in the selected game and output layer.

Related: [[Pokemon Editor]], [[Placement Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
