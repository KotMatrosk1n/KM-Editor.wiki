# Legends Arceus Weather And Gameplay Rules

Weather and Gameplay Rules expose selected PLA world and progression parameters. Gameplay Rules is not the separate native Gameplay Settings menu used by other games, and it does not edit saved progress.

## How To Use It

Validate [PLA 1.1.1](Legends-Arceus-Overview#project-setup), open Weather or Gameplay Rules, and select the relevant area or tab. Start Editing, change supported values, Stage, then Review and Apply. Weather requires compression support; the loose configuration and price script controls do not.

## Weather

Each of seven supported areas exposes eight weather weights. Values are whole numbers from 0 through 10,000, and at least one weight per area must be positive.

These are relative selection weights, not guaranteed weather or percentages. For example, weights of 1 and 3 retain the same ratio as 10 and 30 when the other choices are unchanged. Local or scripted weather can still take precedence.

Weather members live in `bin/archive/field/resident_release.gfpak` and combine with encounter and event edits in one archive write. Area identity, duration fields, story conditions, and development records stay unchanged. [Wild Encounters](Legends-Arceus-Wild-Encounters) explains archive preservation and the 64 MiB limit.

## Gameplay Rules

| Tab | Editable meaning | Preserved boundaries |
| --- | --- | --- |
| Capture | Nine base ball factors, five status factors, and backstrike success factor, each from 0 through 10 | Other capture parameters and special consumers |
| Friendship | Level up, fainting, and experience changes for the existing friendship bands, plus an experience trigger percentage | Band identities and other rules |
| Shiny bonuses | Separate charm, complete research, and perfect research bonus roll counts from 0 through 32 | Base shiny odds, shiny locks, and outbreak bonuses |

Capture factors are multipliers, not direct catch percentages. A factor of 2 does not guarantee a 200% catch chance. Friendship changes are signed values; the experience trigger is a separate percentage from 0 through 100.

The loose rule resources are under `bin/misc/app_config/`. The writer checks parameter names, types, counts, metadata, and protected values. Changing one supported value retains other configuration fields.

## Bag Expansion And Charm Prices

Bag expansion exposes all 39 prices in purchase order. Charm prices depend on how many charms of that type are currently owned. There are 14 independent controls because the first Survival Charm and first Tempting Charm share one stored price.

Prices are whole numbers from 0 through 1,000,000. The displayed cost, affordability check, and payment use the same value. For example, setting one bag expansion to 100 changes that purchase step's price without adding an extra expansion or removing its purchase conditions.

These controls replace selected integer constants in the supported Lua 5.3 seller scripts. Instructions, strings, unlock conditions, item identities, event transitions, and purchase limits are preserved. A modified protected script layout blocks editing rather than allowing a broad rewrite.

## Review And Restoration

Compatible rule, script, weather, and ordinary editor changes share the PLA transaction, History, checkpoints, and Base restoration. Restoring a supported control does not delete unrelated output.

General script authoring, quests, complete starter replacement, base shiny odds patches, FPS, and camera patches are not supplied by these controls. Use [Type Chart](Legends-Arceus-Type-Chart) for the supported matchup editor.
