# IV Screen

IV Screen is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It changes the Pokemon Summary stats graph so pressing X on the stats page shows individual values instead of the game's EV display layer.

The base ExeFS file is not modified. KM Editor writes a generated LayeredFS `exefs/main` after the change plan is reviewed and applied.

## Sword And Shield Support

KM Editor validates the selected game against the `exefs/main` NSO build ID before staging or applying IV Screen output.

Sword and Shield share the same Summary screen behavior, but several Pokemon Summary hook sites sit at different executable offsets. KM Editor chooses the Sword or Shield layout from the detected build ID and regenerates branch instructions for that layout. Low-level helper targets that are shared between the games remain fixed, while Summary/UI hook sites use the game-specific offsets.

For Shield projects, use KM Editor 1.2.0 or newer. Earlier output could identify the feature but did not fully verify that the Shield hook sites matched the intended Summary screen functions.

## What It Changes

The patched summary screen keeps two separate modes:

1. Normal stats mode keeps the game's calculated stat values and normal stat graph behavior.
2. X mode shows raw IV numbers for HP, Attack, Defense, Speed, Special Defense, and Special Attack.

The feature does not use the game's EV stars, Judge display, or light blue EV overlay as an IV signal. Those visual layers are suppressed in the IV Screen path so the screen is about IV numbers only.

## Target File

IV Screen edits:

`exefs/main`

KM Editor reads the NSO, decompresses the `.text` segment, validates expected vanilla instructions or a supported KM IV Screen marker, patches only IV Screen owned regions, and writes a generated LayeredFS `exefs/main`.

## Display Behavior

Pokemon Sword and Pokemon Shield already have a summary graph renderer with an X toggle state. IV Screen reuses that state, but it does not replace the whole renderer.

The working patch uses X aware wrapper slots:

1. In normal stats mode, the wrappers call the original stat and HP value getters.
2. In X mode, the wrappers call the raw IV getter.
3. The X toggle helper keeps the numeric stat panes visible.
4. After the toggle changes, the helper refreshes the summary graph so the text values recalculate immediately.

This split matters because earlier approaches that patched the normal stat graph directly made the blue stats screen show IVs instead of calculated stats. Other approaches reached the game's EV star layer, which looked promising at first but was the wrong data.

## Raw IV Values

IV Screen displays raw stored IV values. It does not currently display Hyper Training adjusted values.

The raw IV getter used by the patch is the same executable routine recorded in the Pokemon Summary runtime reserved regions. The Hyper Training adjusted wrapper is documented in the ledger, but IV Screen does not call it for the displayed numbers.

## EV Display Suppression

The original X mode path can draw EV related visuals:

1. A light blue overlay polygon.
2. Yellow star panes around high EV stats.
3. A center sparkle or highlight layer.

IV Screen suppresses those paths in the patched summary graph. The EV overlay values are zeroed, the star value calls return zero, and the star pane visibility blocks force the panes invisible.

This keeps IV Screen from implying that EV data is IV data.

## Reserved ExeFS Regions

IV Screen owns several `main.text` region families. The exact list is recorded in the reserved region ledger, but the important families are:

| Region family | Purpose |
| --- | --- |
| Legacy secondary and normal hook sites | Older IV Screen layouts are detected and restored during migration. |
| Normal graph value sources | Kept vanilla in the current layout so normal stats mode stays correct. Older IV routing here is treated as legacy output. |
| Multi chart text value sources | Branch into IV Screen wrapper slots for HP and the five non HP stat text panes. |
| Multi chart graph value sources | Branch into IV Screen wrapper slots so graph values follow the same mode split as text values. |
| Yellow graph raw value sites | Suppress the EV overlay contribution in the IV Screen view. |
| Yellow value sources and pane visibility blocks | Suppress the old EV star and sparkle layer. |
| X toggle numeric pane refresh sites | Keep stat number panes visible when the X state changes. |
| X toggle refresh slot | Refreshes the summary graph after the X state changes. |
| IV Screen cave slots | Store the wrapper payloads and migration cleanup payloads. |
| IV Screen marker fragments | Identify supported KM IV Screen output. |

The current value wrappers use these active cave slots:

| Slot | Purpose |
| --- | --- |
| `0x013912F4` | HP current value mode wrapper. |
| `0x01391304` | HP current raw IV branch slot. |
| `0x013916F4` | HP max value mode wrapper. |
| `0x01391704` | HP max raw IV branch slot. |
| `0x01391734` | Non HP stat value mode wrapper. |
| `0x01391744` | Non HP raw IV branch slot. |
| `0x01392854` | Alternate graph stat mode wrapper. |
| `0x01392864` | Alternate graph raw IV branch slot. |

These ranges are separate from [[Catch Cap Editor]] and [[Royal Candy]] ranges. IV Screen can share the generated `exefs/main` file with those editors, but it must not share byte ranges with them.

## Install And Migration Logic

On install, KM Editor checks:

1. Required raw IV, calculated stat, and summary graph routines still match the expected executable anchors.
2. Normal graph, text value, chart value, EV overlay, star pane, X toggle, and wrapper cave regions are vanilla or owned by a supported IV Screen layout.
3. The IV Screen marker is either absent for a fresh install or present with a known layout for reinstall and migration.
4. Reserved cave slots are empty unless the IV Screen marker proves they already belong to IV Screen.

When the patch is applied, KM Editor:

1. Restores legacy hook sites that older IV Screen experiments used.
2. Restores normal graph value calls to vanilla.
3. Writes X aware text and graph wrappers.
4. Suppresses EV overlay and star visuals in the IV Screen view.
5. Writes marker fragments for future detection.

Supported migration includes older layouts that routed the normal graph to IVs, routed the sparkle layer to raw IVs, forced the wrong pane visibility polarity, or used renderer wrapper calls that are no longer part of the final design.

## Uninstall Logic

The uninstall flow is:

1. Stage Uninstall.
2. Review the change plan.
3. Apply.

During apply, KM Editor restores only regions owned by IV Screen from the clean base `exefs/main`.

If Catch Cap Editor or Royal Candy is still installed in the same generated `exefs/main`, KM Editor keeps the generated file and preserves those hooks. If no other independent ExeFS hook remains, KM Editor deletes the generated `exefs/main` so LayeredFS falls back to the clean base file.

IV Screen uninstall does not touch:

1. [[Bag Hook]]
2. [[Starting Items]]
3. [[Catch Cap Editor]]
4. [[Gym Uniform Removal]]
5. [[Royal Candy]]
6. RomFS data or message files

## Relationship To Other Hook Editors

IV Screen is independent:

1. It does not require Bag Hook.
2. It does not use Bag Hook slots.
3. It does not depend on Royal Candy.
4. It does not depend on Catch Cap.
5. It can share generated `exefs/main` with Catch Cap Editor and Royal Candy because each editor owns separate regions.
6. It can coexist with [[Gym Uniform Removal]], which writes a separate build-ID IPS32 patch.

See [[Hook Architecture]] for the shared reserved region model.

## Troubleshooting

If the screen still shows EV stars or no IV numbers after installing, first make sure the generated output root used by your mod loader contains the latest `exefs/main` written by KM Editor.

If staging is blocked, the summary graph bytes may not match vanilla or a supported KM IV Screen layout. KM Editor blocks ambiguous executable states rather than guessing which hook owns the bytes.

If another ExeFS editor is installed, IV Screen should still stage as long as the other editor uses reserved regions recorded in the ledger.
