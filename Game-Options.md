# Game Options

Game Options chooses starting settings and limits the selections players can make in Sword and Shield 1.3.2. Open **Advanced Editors > Game Options** after validating the matching project.

## How To Use It

1. Choose **Start Editing**.
2. For each option, set the desired starting selection to **On** or leave eligible choices at **Default**.
3. Check **Hide** beside any selection players should not be able to choose.
4. Stage the policy, review it in [Changes and Apply](Changes-and-Apply), then apply the output.

Every option must retain a visible starting selection. The editor prevents multiple On selections and prevents hiding the selected start.

## Starting Values And Player Choices

| Selection state | Starting value | Available to the player |
| --- | --- | --- |
| Default | Uses the stock start when eligible, otherwise the first visible Default | Yes, unless hidden |
| On | Explicit start; takes priority over every Default | Yes; this selection cannot be hidden |
| Off | Excluded from starting choices | Yes, unless hidden |
| Hide checked | Cannot be the start | Its label is blanked and navigation skips it |

These states describe the editor policy. They are separate from an option whose actual selections happen to be named On and Off. For example, setting **Battle Effects > Off** to **On** makes disabled battle effects the starting value.

Selecting On changes its siblings to Off. Off alone does not lock a choice out. To start with Battle Style set to Set while allowing players to change it, set Set to On and leave Switch visible. To restrict players to Set, also hide Switch.

Hide applies to individual choices, not the entire option row. Text choices keep their original positions instead of spreading out to fill a hidden choice's space. Hidden numeric audio levels are skipped during navigation.

## When The Policy Applies

Starting values apply during configuration construction, new save initialization and Restore Defaults. This happens before the player needs to open Options. Existing saves keep any visible player choice, including one whose editor state is Off. A saved value that has become hidden falls back to the configured starting value before the affected input or audio settings are applied.

For example, an existing save using Switch keeps it when Switch is visible, even if Set is the configured start. Hiding Switch moves that saved choice to Set. This distinction lets a mod set defaults without repeatedly overwriting player preferences.

## Supported Options

The policy covers Text Speed, Japanese Characters, Battle Effects, Battle Style, Send to Boxes, Give Nicknames, Gyroscope, Vertical and Horizontal Camera Controls, Autosave, Casual Controls, Show Nicknames, Skip Movies, Background Music, Sound Effects and Pokemon Cries. The three audio rows each contain levels 0 through 10, giving 60 selections across 16 options.

The Characters row applies to Japanese hiragana and kanji; other language values remain intact. Audio controls keep the game's normal unlock requirement.

## Output And Compatibility

The policy belongs to `exefs/main`. It uses verified option descriptors and native hooks for the selected 1.3.2 edition. The writer checks the build, original dependencies, owned hook bytes and complete policy before applying or restoring it. It does not edit message archives or introduce a custom save format. Unsupported executable changes are reported instead of patched by guessed offsets.

All option choices stage as one policy so starting values and hiding cannot be combined into an invalid partial state. Other executable owners remain separate. Restore uses the owned original bytes and preserves unrelated executable edits.

An installed [Gameplay Settings](Gameplay-Settings) package contains a separately built combined executable. After applying or restoring Game Options, refresh Gameplay Settings and upgrade its package to include the current policy. [Mod Merger](Mod-Merger) resolves this policy coherently rather than mixing independent fragments of its hooks and descriptors.

## Installed Camera And Battle Choices

When their supported features are installed, [Camera Control](Camera-Control) and [Battle Items](Battle-Items) expose starting and hidden choice policies here. The feature must exist before its choice can be configured. Visible saved choices retain normal persistence; hiding a choice applies its configured fallback. The stock audio unlock rule and unrelated options remain intact.

Related: [Held Item Chance](Held-Item-Chance), [60FPS Patch](60FPS-Patch), [Sword and Shield Troubleshooting](Sword-and-Shield-Troubleshooting).
