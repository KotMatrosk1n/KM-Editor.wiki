# Trainer Dynamax

Trainer Dynamax controls whether the player and opposing trainers have permission to Dynamax in Sword and Shield 1.3.2 trainer battles. It is a Beta editor with separate Enabled and Disabled choices for each side.

## Use The Editor

1. Validate your project in [[Project Setup]] and enable Beta Editors in [[Settings]].
2. Open **Beta Editors > Trainer Dynamax** and select a trainer by clicking its row or using the keyboard.
3. Choose **Enabled** or **Disabled** independently for the player and opponent. Use the separate mass controls to change all battles for one side.
4. Review the changed settings and output inside Trainer Dynamax, then Apply there. These changes do not go through Changes.
5. Use the selected trainer's **Reset to Vanilla** to restore its original permission. Use the editor's full reset when removing the feature.

For example, enable the player and disable the opponent for a normally restricted battle. This permits the player's Dynamax permission checks to proceed while denying the opponent. The player still needs the Band and an eligible Pokemon, and the battle must still allow use at that moment.

## Permission And Team Eligibility

| Setting or condition | Where it belongs |
| --- | --- |
| Player battle permission | Trainer Dynamax |
| Opponent battle permission | Trainer Dynamax |
| Opponent team Can Dynamax flags | [Trainers Editor](Trainers-Editor) |
| Band, Pokemon eligibility and remaining use | Original game rules |
| Opponent choice to use Dynamax | Original battle decision logic |

Enabled overrides the supported battle permission restriction, including normally disabled trainer contexts. It does not edit team flags, bypass Pokemon eligibility, grant the Band, grant additional uses or force an opponent decision. Disabled denies the chosen side even when the original battle permits Dynamax.

## Trainer Identity And Vanilla Values

All 436 original trainer records can receive a setting when used as opponents. The key is the trainer record ID, not a displayed name or a unique occurrence in the story. Two records with the same name remain independent; two battles using the same record share its setting.

The editor has established vanilla permission values for 354 opponent records. The remaining 82 show that their original battle permission is unverified. They remain editable, and Reset to Vanilla preserves original behavior rather than inventing an Enabled or Disabled baseline. A vanilla permission label describes battle permission, not whether the original team or player can actually transform.

Generated Battle Tower opponents use the mass settings. Restricted Sparring records are shared templates. Against two opposing trainers, a Disabled player setting takes precedence when their settings disagree; each opponent keeps its own permission. Allied NPCs, wild battles and raids retain their original behavior.

## Output And Compatibility

This editor writes only `exefs/main`. It reads supported current output with vanilla fallback and registers its exact owned regions in the shared executable ledger. Applying, upgrading or removing Trainer Dynamax preserves independent FPS, Trainer Whiteout and other registered executable changes. Those editors likewise preserve Trainer Dynamax when changing their own regions.

Older recognized Trainer Dynamax output remains readable. An older Normal rules setting retains its original meaning when upgraded; it is not silently converted into a force enable setting. Explicitly select the new value to change that behavior.

Review binds both the requested settings and current files. If either changes, review again. Missing output can be created by a newly reviewed Apply without restoring deleted settings from History. Unknown modifications to owned executable regions remain conflicts.

Trainer Dynamax remains Beta. Permission overrides do not establish that every battle's animation, script continuation or opponent behavior supports the resulting gameplay.

Related: [[Trainer Whiteout]], [[60FPS Patch]], [[ExeFS Patches]], and [[Output Safety And Recovery]].
