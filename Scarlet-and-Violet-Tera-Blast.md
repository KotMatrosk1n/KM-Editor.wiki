# Scarlet And Violet Tera Blast

The Moves editor exposes seven Tera Blast settings for supported Scarlet and Violet 4.0.0 executables. These control behavior that an ordinary move table edit cannot fully describe.

## How To Use It

Open Moves, select Tera Blast, and Start Editing. Change its ordinary move fields or the additional Tera Blast controls, then Stage, Review, and Apply. **Restore Tera Blast defaults** creates drafts for the seven behavior settings without discarding other move drafts.

## Settings

| Control | Meaning |
| --- | --- |
| Type while Terastallized | Match the user's Tera type or keep the move's stored type |
| Category while Terastallized | Use the higher Attack rule, keep the stored category, force Physical, or force Special |
| Stellar power | Whole value from 1 through 255 |
| Stellar effectiveness against Terastallized targets | 0, 0.25, 0.5, 1, 2, or 4 times damage |
| Stellar effectiveness against other targets | 0, 0.25, 0.5, 1, 2, or 4 times damage |
| Attack drop | Zero through six stages; zero disables the drop |
| Sp. Atk drop | Zero through six stages; zero disables the drop |

The default category rule changes to Physical only when Attack is greater than Sp. Atk. Otherwise it retains the stored category, so a tie is not automatically a forced Special result after custom move edits.

Defaults use the Tera type, the higher Attack category rule, Stellar power 100, effectiveness 2 against Terastallized targets and 1 against other targets, and one stage drops for Attack and Sp. Atk. Effectiveness choices are stored enum values: 0, 5, 6, 7, 8, and 9 map to the six multipliers above. They are not arbitrary percentages.

Stellar settings still apply to a Stellar user when the type rule keeps the stored type. For example, choosing stored type does not by itself disable the separate Stellar power or stat drop settings.

## Preview And Ownership

The executable edits keep the move's type and effectiveness previews aligned with its behavior. They preserve Tera Starstorm and unrelated executable data. Unsupported build identities, hook patterns, or dependent preview code make the extra controls unavailable while ordinary move fields remain editable.

Move data and `exefs/main` stage together with separate source checks, then share one reviewed transaction. Failed writes roll back the combined operation. Restoring all seven defaults restores the original owned instructions.

## Output Modes

Standalone writes loose RomFS data and its descriptor alongside `exefs/main`. Trinity Bypass retains its existing installation requirement and writes loose RomFS without changing that descriptor.

When Trinity Mod Manager output includes the executable, RomFS inputs are placed in `trinity-mod-manager-romfs/` beside `exefs/`. Process that inner RomFS folder with the manager and keep the executable in its normal mod location. Do not feed the entire combined output to a RomFS only importer.

Later ordinary edits reuse the existing supported layout, and independent output remains preserved. Related: [Moves](Scarlet-and-Violet-Moves-Editor), [Project Setup](Project-Setup), and [Changes and Apply](Changes-and-Apply).
