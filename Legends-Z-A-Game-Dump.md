# Game Dump

This Legends Z-A page covers exporting supported Z-A editor data to readable files.

It is separate from [[Game Dump]] because the available categories follow the Z-A workflow list.

## What It Shows

* Export category choices for supported Z-A editors.
* Output folder selection.
* Export diagnostics and manifest details after the dump runs.

## What It Exports

Z-A Game Dump can export:

* Pokemon.
* Trainers.
* Static Encounters.
* Gift Pokemon.
* Trade Pokemon.
* Moves.
* Items.
* Text.
* Placement.
* Shops.
* Type Chart.

## Formats

Available formats follow the shared Game Dump tool. Categories can write spreadsheet friendly table output and JSON where the category supports it.

Text writes readable TXT output plus JSON metadata when selected.

## Output Layout

Each selected category writes into its own folder. The dump also includes a manifest with selected categories, files, diagnostics, and game family metadata.

## When To Use This

* Taking a readable snapshot of Z-A data.
* Preparing item price edits for [[Dump Importer|Legends-Z-A-Dump-Importer]].
* Comparing Z-A editor data before and after changes.

## Notes

Unavailable categories stay blocked with diagnostics. Game Dump reads project data and writes export files to the selected destination. It does not write LayeredFS output.
