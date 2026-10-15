# Obedience Level

Obedience Level changes the traded Pokemon level limit for each badge count in Sword and Shield. It is independent of [Catch Cap](Catch-Cap-Editor), friendship, and experience level caps.

## How To Use It

1. Validate the project and open **Advanced Editors > Obedience Level**.
2. Select **Start Editing** and set the limits for zero through eight badges.
3. Stage the values, review the executable output, and Apply.

Each limit is an integer from 1 through 100. The eight badge value is editable too, and limits need not increase. Restore Vanilla selects the original sequence: 20, 30, 40, 50, 60, 70, 80, 90, and 100.

## What A Limit Means

The game retains its original trainer identity and battle mode eligibility checks. Above the configured limit, the normal random disobedience calculation still decides the outcome. The threshold does not force every overlevel Pokemon to refuse every command.

For example, changing the zero badge limit to 30 changes the eligible traded Pokemon threshold without changing capture limits, badge progress, stored levels, or friendship. Pokemon outside the stock obedience eligibility rule remain outside it.

## Executable Ownership

The supported 1.3.2 patch replaces the battle and display formulas with matching nine byte tables. Each table stores one level per badge count, followed by the `OB1` marker. The runtime table is at `main.text+0x008A1FC4` in both editions. The display table is at `main.text+0x0153C364` in Sword and `main.text+0x0153C3F4` in Shield.

Five owned regions total 44 bytes per edition. The patch preserves neighboring capture fields and the original disobedience routine. It adds no runtime module or settings file. Partial tables, foreign formula changes, or unsupported executable identities block staging rather than being overwritten.

Restoring the original progression reverses only those owned ranges. Other supported executable editors remain intact. A changed source invalidates an old Review; recheck repaired or recreated output before applying again.
