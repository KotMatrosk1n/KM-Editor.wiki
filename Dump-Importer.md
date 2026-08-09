# Dump Importer

Dump Importer previews supported CSV, TSV, or JSON files and stages accepted rows into the normal edit session. This shared page covers Sword and Shield plus Scarlet and Violet; Legends Z-A uses [[Legends Z-A Dump Importer]]. Profiles are game scoped, so the selected game decides which columns and row rules are available.

## Before You Start

Validate a writable project and keep the source file outside the Output Root. Preview does not write output, but accepted rows join the current pending session.

## How To Use It

1. Open **Tools > Dump Importer**.
2. Browse to a `.csv`, `.tsv`, or `.json` file.
3. Choose **Preview Import**.
4. Review accepted, skipped, and rejected rows plus diagnostics.
5. Continue to [[Changes and Apply]] for accepted edits.

The import category appears after preview because it comes from the backend profile that accepted the source.

## Preview Pipeline

Preview separates file parsing, profile selection, row checks, and staging. A file that parses successfully can still contain rows that do not satisfy the selected game's profile.

```mermaid
flowchart LR
    A["CSV, TSV, or JSON"] --> B["Parse source"]
    B --> C["Match game-scoped profile"]
    C --> D["Normalize supported headers"]
    D --> E{"Check each row"}
    E -->|"Changed and valid"| F["Accepted"]
    E -->|"Blank or unchanged"| G["Skipped"]
    E -->|"Invalid or conflicting"| H["Rejected with reason"]
    F --> I["Pending edit session"]
```

This is deliberately narrower than Game Dump. Exporters can describe many categories, while an importer profile exists only where KM Editor can map external columns back to verified record fields and run the same range and relationship checks as the editor.

## Supported Item Price Profiles

Every current source needs an `ItemId` column and at least one supported price column. A row is accepted only when it contains at least one valid changed value. Header matching ignores capitalization and non-letter separators such as spaces, hyphens, and underscores.

| Game family | Canonical price columns | Important rule |
| --- | --- | --- |
| Sword and Shield | `BuyPrice`, `SellPrice`, `WattsPrice`, `AlternatePrice` | Buy and Sell share one stored value. If both change, Buy must equal Sell multiplied by 2. |
| Scarlet and Violet | `BuyPrice`, `SellPrice`, `WattsPrice` | Buy and Sell share one stored value and use the same 2 to 1 relationship. |
| Legends Z-A | `Price`, `SellPrice`, `MegaShardPrice`, `ColorfulScrewPrice` | `BuyPrice`, `WattsPrice`, and `AlternatePrice` are supported aliases. See [[Legends Z-A Dump Importer]]. |

`id`, `itemid`, and `item` are accepted aliases for `ItemId`. Sword and Shield also accepts `Buy` or `Price`, `Sell`, `Watts`, and `Alternate` or `AltPrice`. Scarlet and Violet also accepts `Buy` or `Price`, `Sell`, and `BP`, `BPPrice`, or `Watts`. Legends Z-A also accepts `BuyPrice`, `WattsPrice`, and `AlternatePrice` as described on its importer page. Blank cells are ignored. Values outside the selected game's editable range are rejected during preview.

```csv
ItemId,BuyPrice,SellPrice
1,450,225
2,250,125
```

JSON may use an array of objects with the same field names.

```json
[
  {
    "ItemId": 1,
    "BuyPrice": 450,
    "SellPrice": 225
  }
]
```

Header normalization affects spelling, not meaning. `buy_price`, `Buy Price`, and `BUY-PRICE` all match `BuyPrice`; an unknown column does not become editable merely because its name resembles a known field.

### Worked Preview

Using the CSV above against a project where item 1 already costs 450 produces a skipped row for item 1. If item 2 currently costs 300, its `250` and `125` values form a consistent 2 to 1 pair and can be accepted. A third row with Buy 250 and Sell 200 would be rejected because both values claim the same stored relationship but disagree.

Accepted means ready to join the pending session, not written. Open Changes, review the item identities and output targets, then apply through the normal workflow.

## Output And Safety

Accepted rows stage only valid changed values. Blank or unchanged rows are skipped. Rejected rows stage nothing and explain the problem in Diagnostics.

## Common Problems Or Limits

- **No profile appears:** preview the source first and confirm the selected game supports it.
- **Every row is skipped:** values may match the project or contain no editable columns.
- **Rows are rejected:** check headers, IDs, ranges, and duplicate fields.
- **A Game Dump category cannot be imported:** not every export has an import profile.

Related: [[Game Dump]], [[Sword and Shield Items Editor|Items-Editor]], [[Scarlet and Violet Items Editor|Scarlet-and-Violet-Items-Editor]], [[Legends Z-A Dump Importer]], [[Changes and Apply]], [[Error Codes And Diagnostics]]
