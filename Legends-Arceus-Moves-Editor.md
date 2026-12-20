# Legends Arceus Moves Editor

The Moves editor exposes PLA's own move data, including Agile and Strong Style settings and action speed values. It does not translate those mechanics into another game's turn system.

## How To Use It

Validate a PLA 1.1.1 project, open Moves, select a move, and Start Editing. Change the available fields, Stage, then Review and Apply. Move names and descriptions belong to [Text](Legends-Arceus-Text-Editor), while learned moves belong to [Pokemon Data](Legends-Arceus-Pokemon-Editor).

## Filter moves

Choose **Filter** to narrow the list by type, category, power, accuracy, PP, priority, whether a move always hits, or support for Agile and Strong Style. Choose **Apply** in the dialog. Search and filters cover the full list before it is split into pages. **Show only available moves** stays checked because this game already lists only usable moves here.

## Fields And Meaning

| Group | Supported fields |
| --- | --- |
| Ordinary move data | Type, category, power, accuracy, PP, and priority |
| Style behavior | Whether styles are available, Agile power, Strong power, and Strong accuracy |
| Action speed | User values for ordinary, Agile, and Strong use, plus target values for ordinary and Agile use |

Action speed values are signed integers from -100 through 100. They are game parameters, not percentage chances. Accuracy fields accept 0 through 100, and priority accepts -128 through 127. The editor keeps their stored meanings rather than substituting mainline battle rules.

For example, changing ordinary Power does not automatically assign that value to Agile Power or Strong Power. Review each available style field when designing a consistent move.

## Source And Preservation

Moves are separate supported resources under `bin/pml/waza/`. The editor uses the move's stored identity, preserves unknown and unexposed fields, and writes only supported changed data through PLA's shared transaction.

Special move controls can be protected when their behavior depends on other consumers. A visible move record is not permission to edit arbitrary effects, style overrides, or battle code. Invalid intermediate text can remain in the draft, but must be corrected before Stage.

Review checks the current effective source, including supported loose output. Changing source or output files after Review invalidates the old plan. Other Pokemon, Text, and compatible editor changes can remain in the same session.
