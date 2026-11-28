# Legends Z-A Main Mission 20

The Main Mission 20 editor changes the three pokemon shown in the Old Building entrance cutscene in Legends Z-A 2.0.2. The original positions are Gengar on the left, Gengar in the center, and Gastly on the right.

## Change The Cutscene Pokemon

1. Validate a Legends Z-A project with a writable Output Root.
2. Open **Main Missions > Main Mission 20** and choose **Start Editing**.
3. Choose a species for each position you want to replace. For example, change **Left** to Pikachu and leave **Center** and **Right** at their current values.
4. Choose **Stage**, then review and apply the edit in [[Changes and Apply]].

The game reads these positions from `script/lua/bin/release/event_ik/event_ik.blua`. The editor targets the three supported positions in that script. The pokemon that spawn inside the building after the scene use their own encounter entries. Edit them in the [Wild Encounters editor](Legends-Z-A-Wild-Encounters-Editor).
