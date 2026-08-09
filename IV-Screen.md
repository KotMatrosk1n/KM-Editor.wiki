# IV Screen

IV Screen changes the Sword and Shield Pokemon Summary stats page so pressing X shows raw IV values for all six stats.

## Before You Start

Validate the correct game's Base ExeFS and a writable Output Root. Sword and Shield use different verified hook layouts.

## How To Use It

1. Open **Advanced Editors > IV Screen**.
2. Stage Install, review the plan, and apply it.
3. In game, open a Pokemon's Summary stats page and press X.

Use **Stage Uninstall** to restore only IV Screen-owned bytes.

## Example

If a Pokemon stores an Attack IV of 7 but has Hyper Training applied, the normal summary can reflect the calculated battle stat while X mode still displays `7`. That difference is intentional: this view reads raw IV storage, not the effective Hyper Training result.

## Important Behavior

- Normal mode keeps the game's calculated stat display.
- X mode shows raw stored IVs for HP, Attack, Defense, Speed, Sp. Def, and Sp. Atk.
- EV overlays, stars, and sparkle layers are suppressed in the IV view so they are not mistaken for IV data.
- Hyper Training-adjusted values are not shown; these are raw IVs.

The patch adds an alternate presentation path rather than replacing the normal stats calculation:

```mermaid
flowchart LR
    A["Pokemon Summary stats page"] --> B{"X mode active?"}
    B -->|"No"| C["Normal calculated stat display"]
    B -->|"Yes"| D["Read six raw IV values"]
    D --> E["Hide EV overlays, stars, and sparkles"]
```

## Wrapper Architecture

The summary page already has an X-state path. IV Screen routes the visible numeric and graph sources through X-aware wrapper slots:

| Region family | X inactive | X active |
| --- | --- | --- |
| HP current and maximum wrappers | Calls the original HP getters. | Calls the raw IV getter. |
| Five non-HP stat wrappers | Calls the calculated stat getter. | Calls the raw IV getter. |
| Alternate graph wrappers | Keeps the normal graph source. | Uses the same raw IV source as the text. |
| X-toggle refresh | Keeps numeric panes visible and refreshes the summary graph. | Recalculates the displayed values immediately. |
| Yellow graph and pane paths | Preserves normal presentation. | Zeros EV overlay contributions and hides stars and sparkle panes. |

The raw IV getter is anchored at `main.text+0x00779070`. For Sword, the current X-aware wrappers use discrete 12-byte cave slots beginning at `main.text+0x013912F4` and ending with the slot at `main.text+0x01392864`; Shield shifts those Summary-owned sites by `+0x30`. These are reserved slots, not one continuous writable range. Call sites and visibility blocks live in their own reserved Summary ranges. Older layouts that routed the normal graph or the sparkle layer to IV values are recognized only as migration sources.

Install verifies the raw-IV and calculated-stat anchors, the X-toggle refresh path, all wrapper caves, and the marker fragments before writing. This wider ownership check is why an apparently unrelated Summary-screen patch can block installation even when the first displayed hook site still looks vanilla.

## Output And Safety

KM Editor migrates recognized older IV Screen layouts and writes only reserved feature ranges in `exefs/main`. Catch Cap, Royal Candy, and other supported owners remain intact.

## Common Problems Or Limits

- **Normal mode also shows IVs:** the output is an older layout; reinstall with the current editor.
- **EV stars remain visible:** confirm the latest generated executable is loading.
- **Values ignore Hyper Training:** expected; the screen shows raw stored IVs.
- **Staging is blocked:** the summary bytes do not match vanilla or a recognized KM layout.

Related: [[Hook Architecture]], [[Hyper Training]], [[Catch Cap Editor]], [[Sword and Shield Troubleshooting]]
