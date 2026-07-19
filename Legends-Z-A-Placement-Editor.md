# Legends Z-A Placement Editor

Placement Editor changes supported spawner transforms. It groups records by readable game context while keeping their source ownership visible.

## Categories

* **Pokemon Spawners** groups supported Pokemon placement records by area, phase, variant, event, or other resolved context.
* **Item Ball Spawners** groups supported item ball placement records by their resolved context.

The groups and tabs are navigation aids; staging still targets the exact underlying spawner row.

Numbered Wild Zones use one stable **Spawner N** order across Placement and Wild Encounters. Wild Zones and their numbered spawners sort naturally, while transform-only rows keep a descriptive fallback instead of receiving a guessed number.

## What You Can Edit

* position X, Y, and Z;
* rotation pitch, yaw, and roll;
* whether the attach transform is enabled.

Staging adds only those mapped transform fields. Changing a placement does not change a Pokemon encounter slot, fixed encounter payload, item identity, or arbitrary scene object. Use [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] or [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]] for Pokemon data.

Only mapped, data backed spawners appear as editable. A record that exists only in unrelated scene or script data is outside this editor.

See also: [[Wild Encounters Editor|Legends-Z-A-Wild-Encounters-Editor]] · [[Static Encounters Editor|Legends-Z-A-Static-Encounters-Editor]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
