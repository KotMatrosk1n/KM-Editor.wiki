# Dump Importer

Dump Importer previews supported dump files and stages accepted rows into the normal edit session. It replaces the old Spreadsheet Import tool name because the source can now be CSV, TSV, or JSON.

Dump Importer supports import profiles by selected game family. Sword and Shield, Scarlet and Violet, and Pokemon Legends Z-A can each expose their own profiles without sharing row rules.

## How It Flows

```mermaid
flowchart LR
    A["CSV, TSV, or JSON source file"] --> B["Preview Import"]
    B --> C{"Row check"}
    C -->|Accepted| D["Pending edits"]
    C -->|Skipped| E["No change"]
    C -->|Rejected| F["Diagnostics"]
    D --> G["Changes"]
    G --> H["Review"]
    H --> I["Apply"]
```

Preview Import does not write output files. It reads the source, validates the rows, stages accepted edits into the active session, and reports diagnostics for rejected rows. You still review and apply from [[Changes and Apply]].

The import category appears after Preview Import because KM Editor needs the source file and profile result before it can show useful category details.

## Source Picker

Use Browse to choose a source file. The field accepts supported file paths directly too, but Browse is safer and avoids typing mistakes.

Supported extensions:

* `.csv`
* `.tsv`
* `.json`

## Current Import Profile

| Profile | Target | Source | What it edits |
| --- | --- | --- | --- |
| Items Price Dump | Items | CSV, TSV, or JSON | Item buy price, sell price, Watts price, and alternate price |

## Required Fields

The Sword and Shield Items price profile needs an item ID and at least one editable price value.

| Field | Required | Value | Notes |
| --- | --- | --- | --- |
| ItemId | Yes | Existing item ID | The item must already exist in the loaded Items workflow. |
| BuyPrice | No | 0 to 999999 | New buy price. |
| SellPrice | No | 0 to 499999 | New sell price. Writes the same stored item price field as BuyPrice. |
| WattsPrice | No | 0 to 999999 | New Watts price. |
| AlternatePrice | No | 0 to 999999 | New alternate price. |

Do not put both `BuyPrice` and `SellPrice` in the same row. They target the same stored value, so KM Editor asks you to pick one instead of guessing.

## Header Names

CSV and TSV headers are forgiving. Spaces, underscores, and punctuation are ignored, and matching is not case sensitive.

| Wanted field | Accepted headers |
| --- | --- |
| ItemId | `id`, `itemid`, `item` |
| BuyPrice | `buy`, `buyprice`, `price` |
| SellPrice | `sell`, `sellprice` |
| WattsPrice | `watts`, `wattsprice` |
| AlternatePrice | `alternate`, `alternateprice`, `altprice` |

## CSV Example

```csv
ItemId,BuyPrice,WattsPrice,AlternatePrice
1,450,20,9
2,250,,
25,,100,
```

The same data as TSV uses tabs between values.

```text
ItemId	BuyPrice	WattsPrice	AlternatePrice
1	450	20	9
2	250		0
25		100	0
```

## JSON Shape

JSON imports can use an array of row objects.

```json
[
  {
    "ItemId": 1,
    "BuyPrice": 450,
    "WattsPrice": 20,
    "AlternatePrice": 9
  }
]
```

## Preview Status

| Status | Meaning | What happens |
| --- | --- | --- |
| accepted | The row has at least one valid changed value. | KM Editor adds pending edits to the current edit session. |
| skipped | The row is blank or does not change anything. | Nothing is staged for that row. |
| rejected | The row has a problem. | Nothing is staged for that row, and Diagnostics explains why. |

Rejected rows do not write bad data. Fix the file, preview again, and apply only after the preview looks right.

## When To Use This

* Importing supported economy or data passes from [[Game Dump]] output.
* Reviewing bulk changes before they touch LayeredFS output.
* Catching bad rows with readable diagnostics.

## Notes

Dump Importer is an import tool, not a direct file writer. Accepted rows still go through [[Changes and Apply]] so they follow the same review path as manual editor changes.
