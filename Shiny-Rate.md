# Shiny Rate

Shiny Rate changes the global random shiny reroll count used by supported Sword and Shield shiny checks.

## Before You Start

Validate the correct game's Base ExeFS and a writable Output Root. This feature changes random odds; it does not remove encounter-specific shiny locks.

## How To Use It

1. Open **Advanced Editors > Shiny Rate**.
2. Choose Default, Shiny Charm, Masuda, Masuda plus Charm, Always Shiny, or a custom denominator.
3. Stage the rate, review the plan, and apply it.

Custom odds are converted to the smallest supported roll count that meets or exceeds the requested chance. The current patch can make shinies more common than the vanilla `1/4096`, but not rarer.

| Preset | Effective odds | Stored mode |
| --- | ---: | --- |
| Gen 3 | `1/8192` | Displayed but disabled because it is rarer than the supported base rate. |
| Default | `1/4096` | Restores runtime-dependent base logic. |
| Shiny Charm | `1/1366` | Fixed 3 PID rolls. |
| Masuda | `1/683` | Fixed 6 PID rolls. |
| Masuda plus Shiny Charm | `1/512` | Fixed 8 PID rolls. |
| Always Shiny | `1/1` | Replaces the loop-break branch so random checks resolve as shiny. |
| Custom | `1/X`, from `1/2` through `1/4096` | Smallest fixed roll count that reaches the requested chance. |

## Example

Choosing Always Shiny changes the supported loop-break branch so random shiny checks resolve as shiny, but a gift marked never shiny can remain locked. Choosing a custom denominator can also display an effective result slightly different from the requested number because fixed modes store a discrete reroll count, not every possible denominator.

## Important Behavior

The presets apply their effective roll count globally; they do not check whether the player owns a charm or meets breeding conditions. Forced-shiny and never-shiny rules stored in gifts, trades, static encounters, raids, or other data remain separate.

```mermaid
flowchart LR
    A["Global random shiny rerolls"] --> C["Random shiny result"]
    B["Encounter-specific forced or locked rule"] --> D["Final encounter result"]
    C --> D
```

The two layers are intentionally edited in different workflows. Global rerolls do not erase per-record rules.

## Executable Encoding

Shiny Rate owns one eight-byte compare-and-branch range:

| Game | Owned range |
| --- | ---: |
| Sword 1.3.2 | `main.text+0x00D31488` |
| Shield 1.3.2 | `main.text+0x00D314B8` |

Default restores the original compare and conditional break. Fixed mode encodes an immediate roll count in the compare while retaining the supported break shape. Always Shiny keeps the recognized compare and replaces the break with a no-operation instruction. The analyzer also checks the surrounding function and loop dependencies, so matching eight bytes at an unrelated location is not enough to claim the feature.

## Output And Safety

Shiny Rate owns a small control range in `exefs/main`. Default restores vanilla behavior in that range without removing other supported executable edits.

## Common Problems Or Limits

- **A locked encounter is still locked:** edit that encounter's shiny rule in its own editor.
- **Custom odds differ slightly:** only discrete reroll counts are possible.
- **Staging is blocked:** confirm the selected game, executable build, and conflicting mods.

Related: [[Gift Pokemon Editor]], [[Trade Pokemon Editor]], [[Static Encounters Editor]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
