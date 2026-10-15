# Support Board

Support Board changes the BP price of Blueberry Academy club requests in Scarlet and Violet. Search for a request, edit it individually, or assign a price to the filtered selection.

## How To Use It

1. Validate the project, open **Economy > Support Board**, and select **Start Editing**.
2. Enter an integer BP price from 0 through 9,999,999.
3. Stage, review the output plan in Changes, and Apply.

Per record and whole editor **Restore Vanilla** actions restore only the owned price fields through the same workflow.

## Data And Ownership

The source is `world/data/club/ClubRoomBoardInfo/ClubRoomBoardInfo_array.bin`. The original table contains 27 records. The editor's `costBp` value maps to the stored `price_bp` integer and represents an absolute BP cost. Some original indexed titles are blank; those rows remain available as unnamed requests rather than being discarded.

For example, setting one request to 100 changes its price while preserving its unlock conditions, identity, and other fields. It does not mark the request completed, refund an earlier purchase, or modify a save's BP balance. [BBQ Rewards](BBQ-Rewards) controls earning BP separately.

Existing Output Root data takes precedence over Base RomFS. Writes preserve independent values and reject unsupported expansion or conflicting source revisions. The normal RomFS output modes, History, and recovery apply. No executable or script patch is added by this editor.
