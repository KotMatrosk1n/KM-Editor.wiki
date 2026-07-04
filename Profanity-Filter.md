# Profanity Filter

Profanity Filter is a Tools workflow for Pokemon Sword and Pokemon Shield projects. It changes the name input callback so player names and Pokemon nicknames treat the profanity check result as clean.

The base ExeFS folder is not modified. KM Editor writes reviewed LayeredFS output after the tool is installed, and uninstall restores only the bytes owned by Profanity Filter.

## Current Support

Profanity Filter supports the Sword and Shield 1.3.2 executables used by the current Sword and Shield ExeFS workflows.

| Game | Build ID | Patch site |
| --- | --- | --- |
| Pokemon Sword 1.3.2 | `A3B75BCD3311385AEED67FBEEB79CBB7BF02F471` | `main.text+0x00EF1228` |
| Pokemon Shield 1.3.2 | `A16802625E7826BF83B6F9708E475B912A9AB7DF` | `main.text+0x00EF1258` |

If the selected project game does not match the detected executable build, staging is blocked instead of applying the wrong game's name input offset.

## What It Changes

The tool replaces one call-result instruction in `exefs/main` with the KM clean-result instruction.

```mermaid
flowchart LR
    A["Name input"] --> B["Game profanity check"]
    B --> C["KM clean result"]
    C --> D["Name accepted by normal input flow"]
```

It does not edit the word list, save data, Pokemon data, trainer data, text files, or RomFS files. It only changes the supported name input check site in the generated `exefs/main`.

## Install Flow

1. Open Profanity Filter from Tools.
2. Refresh status if needed.
3. Install.
4. Review the tool result and diagnostics.

Profanity Filter keeps its staging and apply flow inside the tool page. It does not send pending rows to [[Changes and Apply]].

## Uninstall Flow

Uninstall restores only the Profanity Filter owned instruction from the clean base executable. If other supported ExeFS edits are still present, KM Editor keeps the generated `exefs/main` and preserves those edits. If the restored file matches the clean base executable, KM Editor removes the generated file so LayeredFS falls back to base.

## Compatibility

Profanity Filter uses the same reserved-region ownership model as the other Sword and Shield ExeFS tools. It can coexist with supported KM edits that own different regions, including [[60FPS Patch]], [[Catch Cap Editor]], [[Hyper Training]], [[IV Screen]], [[Shiny Rate]], [[Type Chart]], [[Fashion Unlock]], [[Dynamax Adventures]], and [[Royal Candy]].

If another mod already changed the same name input call site, KM Editor reports a blocked or diagnostic state instead of guessing how to merge it.

## When To Use This

* Allowing player names that the vanilla name input filter would reject.
* Allowing Pokemon nicknames that the vanilla name input filter would reject.
* Keeping the bypass removable without deleting unrelated supported ExeFS edits.

## Troubleshooting

If staging is blocked, confirm that the selected game matches the base ExeFS and that the project uses a supported Sword or Shield 1.3.2 `exefs/main`.

If names are still rejected, make sure the output root contains the generated `exefs/main` and that your mod loader is loading that output.

If uninstall does not remove `exefs/main`, another supported executable edit may still be installed. That is expected when another tool still owns bytes in the generated file.
