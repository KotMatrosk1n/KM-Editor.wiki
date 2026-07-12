# IV Screen

IV Screen changes the Sword and Shield Pokemon Summary stats page so pressing X shows raw IV values for all six stats.

## Before You Start

Validate the correct game's Base ExeFS and a writable Output Root. Sword and Shield use different verified hook layouts.

## How To Use It

1. Open **Advanced Editors > IV Screen**.
2. Stage Install, review the plan, and apply it.
3. In game, open a Pokemon's Summary stats page and press X.

Use **Stage Uninstall** to restore only IV Screen-owned bytes.

## Important Behavior

- Normal mode keeps the game's calculated stat display.
- X mode shows raw stored IVs for HP, Attack, Defense, Speed, Sp. Def, and Sp. Atk.
- EV overlays, stars, and sparkle layers are suppressed in the IV view so they are not mistaken for IV data.
- Hyper Training-adjusted values are not shown; these are raw IVs.

## Output And Safety

KM Editor migrates recognized older IV Screen layouts and writes only reserved feature ranges in `exefs/main`. Catch Cap, Royal Candy, and other supported owners remain intact.

## Common Problems Or Limits

- **Normal mode also shows IVs:** the output is an older layout; reinstall with the current editor.
- **EV stars remain visible:** confirm the latest generated executable is loading.
- **Values ignore Hyper Training:** expected; the screen shows raw stored IVs.
- **Staging is blocked:** the summary bytes do not match vanilla or a recognized KM layout.

Related: [[Hook Architecture]], [[Hyper Training]], [[Catch Cap Editor]], [[Sword and Shield Troubleshooting]]
