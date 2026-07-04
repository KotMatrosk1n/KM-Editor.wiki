# ExeFS Patches

This page is kept for older links. The old generic ExeFS Patch Manager surface has been replaced in the normal navigation by dedicated hook aware editors.

Use these pages instead:

* [[Hook Architecture]] for the shared reserved region model.
* [[Bag Hook]] for the shared startup item AMX hook.
* [[60FPS Patch]] for Sword and Shield frame pacing, battle scheduler, model animation, and move-effect timing.
* [[Profanity Filter]] for Sword and Shield name input filter bypass.
* [[Catch Cap Editor]] for badge based catch caps.
* [[Hyper Training]] for the Battle Tower NPC level cutoff.
* [[Gym Uniform Removal]] for keeping the player's current outfit during gym challenges and gym leader battles.
* [[IV Screen]] for raw IV numbers on the Pokemon Summary stats graph.
* [[Shiny Rate]] for random shiny reroll odds.
* [[Type Chart]] for type-effectiveness table edits in `main.ro`.
* [[Dynamax Adventures]] for Max Lair identity mirrors that support proven normal route Pokemon edits.
* [[Royal Candy]] for Royal Candy ExeFS and Bag Hook slot 1 behavior.
* [[Starting Items]] for Bag Hook slots 2-20.
* [[Hyperspace Bypass]] for the Scarlet and Violet Hyperspace move user gate.

## Why The Generic Page Was Retired From Navigation

Executable patching is safest when each feature owns a documented region and has its own install and uninstall flow. The supported release hook editors do that:

* Royal Candy restores only bytes owned by Royal Candy.
* 60FPS Patch restores only its timing bytes and generated move-effect BSEQ output.
* Profanity Filter restores only its owned name input call instruction.
* Catch Cap restores only bytes owned by Catch Cap, including its runtime capture gate.
* Hyper Training restores only its NPC script, dialogue, and runtime cutoff checks.
* Gym Uniform Removal writes a build-ID IPS32 patch and removes only that generated IPS file on uninstall.
* IV Screen restores only bytes owned by IV Screen, including legacy summary graph experiments it can migrate.
* Shiny Rate restores only the shiny reroll compare and break branch bytes.
* Type Chart restores only the reserved `main.ro` effectiveness table bytes.
* Dynamax Adventures restores only its hardcoded summary mirror, validator mirror branches, and recognized boss target stubs.
* Hyperspace Bypass restores only the Scarlet and Violet Hyperspace gate instruction it owns.
* Bag Hook owns the AMX grant route and cascades dependent cleanup.
* Starting Items only writes Bag Hook slot payload.

The generic ExeFS concept still exists technically, but the workflow now favors named editors with explicit ownership and dependency rules.

Named ExeFS editors detect the supported build IDs before writing. Sword and Shield editors use the supported 1.3.2 executable layouts. Hyperspace Bypass uses the supported Scarlet and Violet 4.0.0 layouts. If the detected build ID and selected project game disagree, KM Editor blocks the patch rather than applying one game's offsets to another executable.
