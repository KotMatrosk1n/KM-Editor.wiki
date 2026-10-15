# Snacksworth

Snacksworth changes which legendary treats can be earned from solo and group quests in Scarlet and Violet. Each treat has separate eligibility choices for both editions. The editor also offers **Make all treats solo**.

## How To Use It

1. Validate the project, open **Encounters & Pokemon Sources > Snacksworth**, and select **Start Editing**.
2. Choose a treat and set its Scarlet and Violet solo and group eligibility. The displayed base values provide a comparison.
3. Stage the changes, inspect the table and supported dialogue updates in Changes, and Apply.

Per treat and whole editor **Restore Vanilla** actions restore the owned eligibility values. They do not reset player progression.

## Stored Meaning

The source is `world/data/event/s2_sub_012_legend_poke/release_poke/release_poke_array.bin`. Its 25 treat records contain stable identities, species and item references, a state key, and four Boolean eligibility fields: `solo_scarlet`, `solo_violet`, `group_scarlet`, and `group_violet`.

| Solo | Group | Eligibility in that edition |
| --- | --- | --- |
| Off | Off | Neither quest route |
| On | Off | Solo only |
| Off | On | Group only |
| On | On | Both routes |

For example, making one treat solo in Scarlet changes its Scarlet solo eligibility. Review the other three choices deliberately; one edition's flags do not imply the other's. The editor preserves the treat's species, item, state key, and other records. It does not grant the treat immediately or reset a completed encounter.

## Dialogue And Shared Output

The writer updates two recognized dialogue rows in each supported game language, preserving the remaining solo count variable, plural controls, and paired text tables. Only original or exactly recognized generated wording is replaced. Later custom Text edits survive and produce a diagnostic explaining that they were preserved.

In a combined session, explicit Text edits retain their own meaning. Restoring eligibility can also repair recognized generated dialogue when its table output has been deleted. Unknown wording is never permission to replace a complete message file.

The changes remain RomFS table and text edits in the selected output mode, with normal source checks and recovery. Saved progression and quest state still determine the in-game encounter sequence. No executable or script patch is added.

Related: [BBQ Rewards](BBQ-Rewards), [Text Viewer](Text-Viewer), and [Scarlet and Violet Overview](Scarlet-and-Violet-Overview).
