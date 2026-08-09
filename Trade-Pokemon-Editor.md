# Trade Pokemon Editor

Trade Pokemon edits supported in-game trades for Sword and Shield plus Scarlet and Violet. Legends Z-A uses [[Legends Z-A Trade Pokemon Editor]]. The selected game determines the supported trade format and fields.

## Before You Start

Validate the selected game and confirm both the requested Pokemon and the Pokemon the player receives.

## How To Use It

1. Open **Encounters & Pokemon Sources > Trade Pokemon**.
2. Select the exact trade record and review its source.
3. Edit the enabled requested-Pokemon, received-Pokemon, move, relearn, trait, IV, or trainer fields.
4. Stage and review the record in [[Changes and Apply]].

**Remove Trade Shiny Lock** stages eligible shiny-rule changes after confirmation.

## Example

For a Sword and Shield trade, changing the requested Pokemon and the received Pokemon updates the mapped trade record. If the NPC still asks for the original species in dialogue, update that message separately. Any event or progression gate also remains in its script.

## Game Differences

Sword and Shield can expose Dynamax, Gigantamax, requested-nature, relearn-move, and memory data. Scarlet and Violet can expose four move slots, Tera type, and scale, while showing its event labels for identification. The selected game receives only fields from its own trade schema.

```mermaid
flowchart LR
    A["Trade record"] --> B["Requested Pokemon rules"]
    A --> C["Received Pokemon data"]
    D["Dialogue entry"] --> E["What the NPC says"]
    F["Event script"] --> G["When the trade can run"]
```

These are related at runtime but remain separate ownership domains in the editor.

Sword and Shield trade records normally come from `romfs/bin/script_event_data/field_trade.bin`. The older `field_trade_data.bin` path is also recognized; staging preserves the selected source and does not rename or migrate unrelated files.

## Output And Safety

Only represented fields are staged; unexposed and unchanged record data is preserved.

## Common Problems Or Limits

- **The NPC asks for the old Pokemon in dialogue:** update the corresponding [[Text Viewer]] entry.
- **The trade does not trigger:** scripts and progression can still gate the record.
- **A game-specific control is absent:** it is not part of the selected game's schema.

Related: [[Gift Pokemon Editor]], [[Text Viewer]], [[Sword and Shield Pokemon Editor|Pokemon-Editor]], [[Scarlet and Violet Pokemon Editor|Scarlet-and-Violet-Pokemon-Editor]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
