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

## Supported Item Price Profiles

Every current source needs an `ItemId` column and at least one supported price column. A row is accepted only when it contains at least one valid changed value. Header matching ignores capitalization and non-letter separators such as spaces, hyphens, and underscores.

| Game family | Accepted price columns | Important rule |
| --- | --- | --- |
| Sword and Shield | `BuyPrice`, `SellPrice`, `WattsPrice`, `AlternatePrice` | Buy and Sell share one stored value. If both change, Buy must equal Sell multiplied by 2. |
| Scarlet and Violet | `BuyPrice`, `SellPrice`, `WattsPrice` | Buy and Sell share one stored value and use the same 2 to 1 relationship. `BPPrice` is also accepted for Watts. |
| Legends Z-A | `Price`, `SellPrice`, `MegaShardPrice`, `ColorfulScrewPrice` | `BuyPrice`, `WattsPrice`, and `AlternatePrice` are supported aliases. See [[Legends Z-A Dump Importer]]. |

`id`, `itemid`, and `item` are accepted aliases for `ItemId`. Blank cells are ignored. Values outside the selected game's editable range are rejected during preview.

```csv
ItemId,BuyPrice,SellPrice
1,450,225
2,250,125
```

JSON may use an array of objects with the same field names.

## Output And Safety

Accepted rows stage only valid changed values. Blank or unchanged rows are skipped. Rejected rows stage nothing and explain the problem in Diagnostics.

## Common Problems Or Limits

- **No profile appears:** preview the source first and confirm the selected game supports it.
- **Every row is skipped:** values may match the project or contain no editable columns.
- **Rows are rejected:** check headers, IDs, ranges, and duplicate fields.
- **A Game Dump category cannot be imported:** not every export has an import profile.

Related: [[Game Dump]], [[Sword and Shield Items Editor|Items-Editor]], [[Scarlet and Violet Items Editor|Scarlet-and-Violet-Items-Editor]], [[Legends Z-A Dump Importer]], [[Changes and Apply]], [[Error Codes And Diagnostics]]
