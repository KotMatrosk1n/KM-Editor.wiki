# Trainer Whiteout

Trainer Whiteout changes whether a defeat against a selected trainer triggers the game's whiteout behavior in Sword and Shield 1.3.2. It is a Beta editor with a searchable table of 436 original trainer records.

## Use The Editor

1. Validate your paths in [[Project Setup]] and enable Beta Editors in [[Settings]].
2. Open **Beta Editors > Trainer Whiteout**, choose **Start Editing**, and select a trainer anywhere on its row.
3. Set **Whiteout enabled?** to **Yes** or **No**. Use **Reset to Vanilla** for the selected trainer, or **Enable Whiteout All** and **Disable Whiteout All** for mass changes.
4. Stage the settings and open [[Changes and Apply]]. Review the actual target scripts and any required executable output, then Apply.

No preserves the original defeat result while suppressing the supported whiteout path. It does not turn a loss into a win or guarantee that every surrounding story scene will continue as if the player won.

## Record Scope

The setting belongs to the trainer ID when that record is an opponent. Two trainers with the same displayed name can have independent settings. Repeated uses of the same ID share one setting. Allied NPCs are excluded. If opposing trainers disagree in one battle, No takes precedence.

Reset to Vanilla restores the original battle behavior rather than forcing Yes everywhere. Existing output with different settings in surviving routes can appear as Mixed. Generated Battle Tower opponents are outside the individual roster controls. Restricted Sparring retains its cleanup before a requested whiteout.

## Scripts And Executable Ownership

Trainer Whiteout maps trainer IDs to their supported battle launch scripts under `romfs/bin/script/amx/`. It writes the scripts required by the selected settings. Tournament and Restricted Sparring routes can additionally require callbacks in `exefs/main`.

```mermaid
flowchart LR
    A["Selected trainer IDs and settings"] --> B["Supported battle routes"]
    B --> C["Required AMX scripts"]
    B --> D["Facility callbacks when required"]
    C --> E["Combined reviewed output"]
    D --> E
```

For example, changing two trainer records does not mean writing two files: they may share a script, occur in several scripts, or need a facility callback. The output plan reflects those routes rather than every script supported by the editor. Custom script routing can require broader coverage when the original route map no longer proves a narrower target set. Older recognized output may also need a one time cleanup of obsolete copies for the trainers currently being changed; settings for other trainers remain untouched.

Whiteout and [[Raid Dens]] can share `romfs/bin/script/amx/wide_road.amx`. Each preserves the other's recognized changes. Executable callbacks have their own registered regions, separate from [[60FPS Patch]] and [[Trainer Dynamax]]. Applying or removing those features preserves the remaining owners.

## Recovery And Limits

Forced defeats enter recovery as the battle call returns, before the surrounding battle scene resumes. This avoids the opening Peony scene transition crash when Whiteout is Yes. Wins and Whiteout No retain their normal continuation and cleanup.

Recognized older Whiteout scripts receive updated recovery helpers during the next reviewed Whiteout Apply, including installed scripts beyond the currently selected trainer. Existing trainer choices remain intact. Staging the already selected value can still prepare that upgrade; opening the project alone does not rewrite output.

Missing output falls back to vanilla. Apply creates only the output required by the pending settings, without replaying deleted settings from History. Invalid scripts, unsupported executable modifications and files changed after Review require correction or a fresh Review.

Trainer Whiteout remains Beta. The control covers supported defeat handling for original roster IDs; it does not author new battle scripts or guarantee every modified story branch.

Related: [[Trainers Editor]], [[Trainer Dynamax]], [[Raid Dens]], and [[Changes and Apply]].

## Compatible Executable Growth

Whiteout can coexist with supported tools that grow the executable text region. It still checks build identity, segment addresses, bounds and its owned instructions. Applying or removing Whiteout preserves unrelated executable content and registered 60FPS changes.
