# Shiny Rate

Shiny Rate changes the global random shiny reroll count used by supported Sword and Shield shiny checks.

## Before You Start

Validate the correct game's Base ExeFS and a writable Output Root. This feature changes random odds; it does not remove encounter-specific shiny locks.

## How To Use It

1. Open **Advanced Editors > Shiny Rate**.
2. Choose Default, Shiny Charm, Masuda, Masuda plus Charm, Always Shiny, or a custom denominator.
3. Stage the rate, review the plan, and apply it.

Custom odds are converted to the nearest supported reroll count. The current patch can make shinies more common than the vanilla `1/4096`, but not rarer.

## Important Behavior

The presets apply their effective roll count globally; they do not check whether the player owns a charm or meets breeding conditions. Forced-shiny and never-shiny rules stored in gifts, trades, static encounters, raids, or other data remain separate.

## Output And Safety

Shiny Rate owns a small control range in `exefs/main`. Default restores vanilla behavior in that range without removing other supported executable edits.

## Common Problems Or Limits

- **A locked encounter is still locked:** edit that encounter's shiny rule in its own editor.
- **Custom odds differ slightly:** only discrete reroll counts are possible.
- **Staging is blocked:** confirm the selected game, executable build, and conflicting mods.

Related: [[Gift Pokemon Editor]], [[Trade Pokemon Editor]], [[Static Encounters Editor]], [[Hook Architecture]], [[Sword and Shield Troubleshooting]]
