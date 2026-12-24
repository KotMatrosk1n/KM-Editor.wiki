# Legends Z-A Side Missions 103 and 111

Change the pokemon shown with a trainer while keeping the battle team independent.

1. Under **Side Missions**, open **Side Mission 103** or **Side Mission 111** and start editing.
2. Choose a species and form for each slot you want to change. Check the sprite previews.
3. Save to the session, open [Changes](Changes-and-Apply), review, and apply. Use [Trainers](Legends-Z-A-Trainers-Editor) for the battle team.

## Side Mission 103

The five choices control the Furfrou League scenes. For example, give the champion's shiny Furfrou the La Reine Trim before and after battle and keep Natural Trim on her battle team. Changing the scene leaves party moves, levels, and held items alone.

## Side Mission 111

Cleffa and Pichu each use one field record across both conversations and later visits. Replace Cleffa with Eevee to show Eevee before and after battle and in the overworld after completion. You can still face Cleffa in battle.

The editor finds the two records by unique ID in `pokemon_data_array.bin`. It writes the selected records and leaves the event script and trainer data alone. If the source changed during editing, reload the mission before staging again.

See also [Side Missions 96 and 104](Legends-Z-A-Side-Missions-96-and-104).
