# Gameplay Settings

Gameplay Settings provides build-guarded Experience Share, Experience Rate, and Level Cap controls for supported Sword and Shield, Scarlet and Violet, and Legends Z-A projects. It appears under **Beta Editors** because every control is intentionally limited to the executable paths KM Editor can verify for that game and build.

This is an Output Root editor. It never modifies Base ExeFS, and it does not add an in-game menu. The generated settings are fixed in the resulting `exefs/main` until you review and apply another configuration.

## How To Use It

1. Select the exact game and validate clean Base RomFS, clean Base ExeFS, and a separate Output Root in [[Project Setup]].
2. Open **Beta Editors > Gameplay Settings**.
3. Read the scope shown on each control. An available control has matched the selected game, supported build, executable layout, and owned instruction regions.
4. Acknowledge the Beta warning, choose the settings, and select **Review Changes**.
5. Confirm the exact before and after values in the single-use review.
6. Select **Apply Settings**. Use **Set Vanilla Values** and repeat the review when you want to remove the supported changes.

If Base ExeFS or Output Root is missing, the editor routes back to Project Setup. If the output needs recovery, finish that recovery in [[Output Safety And Recovery]] before reviewing another settings change.

## Supported Builds

| Game | Supported build | Experience Share | Experience Rate | Level Cap |
| --- | --- | --- | --- | --- |
| Sword and Shield | 1.3.2 | Battle and catch recipients that use the verified retail Share decision | Final battle and catch awards after the retail calculator and modifiers | Final battle and catch awards on the same verified path |
| Scarlet and Violet | 4.0.0 | Eligible nonparticipants on the verified additional-party normal battle path | Awards returned by the verified normal battle calculator | Standard local-player party recipients on the verified normal battle award path |
| Legends Z-A | 2.0.2 | The two verified battle award builders and their retail participant checks | Final award accumulation on both verified battle paths | Final recipient totals on both verified battle paths |

The selected edition must match its own exact executable profile. A supported version number by itself is not enough when the executable identity, layout, or protected bytes differ.

## What The Controls Mean

### Experience Share

Experience Share decides whether the verified award path includes eligible nonparticipants. Turning it off restores the supported path's disabled decision. Turning it back on restores the exact retail decision instruction.

The active participant path in Scarlet and Violet remains retail behavior. Sword and Shield and Legends Z-A use the separate verified paths named in the table above.

### Experience Rate

Experience Rate accepts 0 through 500 percent in 10 percent steps. It scales only the verified final award path for the selected game.

- A zero original award remains zero.
- A zero percent rate produces zero.
- A nonzero rate keeps a positive award at least one after flooring.
- Large calculations saturate instead of wrapping.
- Returning the rate to 100 percent removes the owned rate patch.

### Level Cap

Level Cap accepts levels 1 through 100. It limits the final supported award so that the recipient does not advance beyond the selected level. A recipient already above the cap is not lowered, and the cap uses that Pokemon's retail species and form growth rule.

The cap is deliberately bounded. Candy, item, scripted, Camp, Poke Jobs, Picnic, auto-battle, and other unlisted award sources keep retail behavior. The editor states the applicable exclusions for the selected game.

Enabled level 100 is a recognized pass-through installed state. A disabled cap at level 100 is canonical vanilla.

## Review And Output Ownership

```mermaid
flowchart LR
    A["Verified Base ExeFS main"] --> C["Recognize current settings"]
    B["Recognized effective Output Root main"] --> C
    C --> D["Create single-use review"]
    D --> E["Recheck source, output, and ownership"]
    E --> F["Write or delete managed exefs/main"]
```

Load, review, and apply each verify the clean base, current effective executable, output target, and ownership state. A review expires after ten minutes and can be used only once. A changed base, changed output, different project, stale output inventory, or recovery state requires a new review.

Gameplay Settings can compose with compatible KM-managed executable features. It changes only its recognized hooks and owned code, preserving unrelated recognized content and other active ownership claims.

A pre-existing `exefs/main` without matching project ownership is editable only when the exact game-build analyzer recognizes the complete effective image. The first reviewed apply then records bounded Gameplay Settings ownership while preserving unrelated bytes. Adopted files are not eligible for whole-file deletion. An unknown build, malformed image, protected-target conflict, or unrecognized patch remains blocked and is never adopted or overwritten.

Returning every available setting to vanilla restores the exact owned base regions. If Gameplay Settings was the only reason KM Editor created the executable and the result matches the verified base byte for byte, Apply removes the redundant Output Root override and its ownership record. A safely adopted pre-existing file remains in place even when its recognized settings return to vanilla. If another compatible feature still needs the file, its claims and bytes remain.

## Worked Example

Suppose a Sword 1.3.2 project uses Experience Share off, Experience Rate 50 percent, and Level Cap 50.

1. The review lists all three changed values and one managed `exefs/main` target.
2. Apply changes only the verified battle and catch award paths.
3. Camp, Poke Jobs, candy, and scripted awards remain unchanged.
4. Setting Share on, Rate to 100 percent, and Level Cap off creates the verified inverse.
5. If no other managed executable feature remains, the redundant output executable is removed instead of leaving a vanilla copy.

## Important Limits

- Generated executable output is locked to the exact supported game build. Remove or disable an old executable override before updating the game, then regenerate only after KM Editor supports the new build.
- Unknown changes inside protected hooks or owned code regions block the editor. KM Editor does not guess how to merge foreign executable code.
- This page describes static Output Root settings. There is no title-native menu, runtime settings file, or injected runtime module.
- The controls cover only the paths listed above. A visible setting must not be interpreted as a global rule for every possible Experience source.

See also [[ExeFS Patches]], [[Editing Workflow]], and [[Output Safety And Recovery]].
