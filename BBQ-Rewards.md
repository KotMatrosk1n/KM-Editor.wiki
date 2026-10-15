# BBQ Rewards

BBQ Rewards changes the BP earned from Blueberry Quests in Scarlet and Violet. Edit one quest or use the current search and Normal, Bonus, or Group filter to apply a value to several records.

## How To Use It

1. Validate the project, open **Economy > BBQ Rewards**, and select **Start Editing**.
2. Select a quest and enter its BP reward, or set a reward for the filtered selection.
3. Stage the changes, inspect the plan in Changes, and Apply.

Values are integers from 0 through 9,999,999. **Restore Vanilla** is available for a record or the editor's fields and follows the same staged workflow.

## Data And Ownership

The editor reads `world/data/club/MissionInfo/MissionInfo_array.bin` through the selected RomFS source. Quest identity includes its type, ID, difficulty, and exact source revision. The edited `rewardBp` value is the BP reward, not a multiplier or the quest's completion target. The original table contains 64 quest records.

For example, filtering Group quests and assigning 500 changes the reward field for the filtered records. It preserves their goals, difficulty, other quest types, and unrelated table fields. Restoring one quest restores only that editor-owned reward from Base RomFS.

Current output takes precedence over clean base data. Scalar changes preserve unknown bytes; a missing stored field is expanded only for a recognized schema. An externally changed source invalidates the old review. These changes use the normal RomFS output mode and do not patch the executable or edit a player's BP balance or quest progress.

See [Support Board](Support-Board) for BP spending and [Snacksworth](Snacksworth) for legendary treat eligibility. Saved quest refresh and game progression can affect when a table change becomes visible in game.
