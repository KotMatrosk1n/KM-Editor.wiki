# Legends Z-A Main Mission 20

The Main Mission 20 editor changes the species and form of the three pokemon at the Old Building entrance and the pokemon that returns after the battles in Legends Z-A 2.0.2. The original lineup is Gengar on the left, Gengar in the center, Gastly on the right, and Gengar after the battles.

## Change The Cutscene Pokemon

1. Validate a Legends Z-A project with a writable Output Root.
2. Open **Main Missions > Main Mission 20** and choose **Start Editing**.
3. Choose a species and an available form for each slot you want to edit. To keep the entrance lineup and change the dialogue name, edit only **After the battles**, for example by choosing Gastly.
4. Choose **Stage**, then review and apply the edit in [[Changes and Apply]].

The returning pokemon’s species supplies the name in both dialogue lines. The game reads the four cutscene slots from `script/lua/bin/release/event_ik/event_ik.blua`. Use the [Wild Encounters editor](Legends-Z-A-Wild-Encounters-Editor) for the encounters inside the building.
