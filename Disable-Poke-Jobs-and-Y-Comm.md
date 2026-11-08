# Disable Poke Jobs And Y Comm

Sword and Shield have separate **Disable Poke Jobs** and **Disable Y Comm** controls under **Advanced Editors**. Enable the option you want, then Stage, Review, and Apply. To bring back access, choose **Restore to Vanilla** in that editor and review and apply the restoration.

## Disable Poke Jobs

The toggle hides Poke Jobs on Pokemon Center terminals and blocks its selection. Boxes, Loto-ID, Card Maker, and Quit remain available. Job assignments, rewards, and saved Pokemon stay intact.

The editor changes two menu instructions in `romfs/bin/script/amx/pokemoncenter.amx`. For example, a compatible change to another terminal choice can remain when the Poke Jobs entry is hidden or restored. An unsupported edit to a required menu instruction blocks the operation.

## Disable Y Comm

The toggle hides the field panel and blocks the Y button from opening the Y Comm menu. The main menu still opens Mystery Gift or the configured [custom gift receiver](Royal-Gift-and-Mystery-Gift).

Review shows the input change in `exefs/main` for the supported 1.3.2 build and the panel change in `romfs/bin/appli/live_comm/bin/live_comm_top_00.arc`. The editor preserves compatible independent changes to the executable and archive. Conflicting changes to the same input instruction or required layout can block Apply. Refresh and upgrade an installed Gameplay Settings package after changing this executable policy.

See [Changes and Apply](Changes-and-Apply) for the review and recovery workflow.
