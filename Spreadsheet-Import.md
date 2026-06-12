# Spreadsheet Import

Spreadsheet Import loads CSV and TSV files, previews the edits, and sends accepted rows into the same Changes page used by the normal editors. It is for bulk edits that deserve structure instead of 400 manual clicks and quiet despair.

Right now it supports one profile:

| Profile | Target | File type | What it edits |
| --- | --- | --- | --- |
| Items Price CSV/TSV | Items | CSV or TSV | Item buy price, sell price, Watts price, and alternate price |

It does not import `.xlsx` files yet. Export from your spreadsheet app as CSV or TSV first.

## How It Flows

```mermaid
flowchart LR
    A["CSV or TSV file"] --> B["Preview Import"]
    B --> C{"Row check"}
    C -->|Accepted| D["Pending Items edits"]
    C -->|Skipped| E["No change"]
    C -->|Rejected| F["Diagnostics"]
    D --> G["Changes"]
    G --> H["Review"]
    H --> I["Apply"]
```

Preview Import does not write output files. It stages accepted edits, then you review and apply them from [[Changes and Apply]].

## Required Format

The file needs a header row. `ItemId` is required. At least one editable price column is required.

| Column | Required | Value | Notes |
| --- | --- | --- | --- |
| ItemId | Yes | Existing item ID | The item must already exist in the loaded Items workflow. |
| BuyPrice | No | 0 to 999999 | New buy price. |
| SellPrice | No | 0 to 499999 | New sell price. Writes the same stored item price field as BuyPrice. |
| WattsPrice | No | 0 to 999999 | New Watts price. |
| AlternatePrice | No | 0 to 999999 | New alternate price. |

Do not put both `BuyPrice` and `SellPrice` in the same row. They are two ways of editing the same stored item table value, so KM Editor asks you to pick one instead of guessing.

## Header Names

Headers are forgiving. Spaces, underscores, and punctuation are ignored, and the match is not case sensitive.

| Wanted field | Accepted headers |
| --- | --- |
| ItemId | `id`, `itemid`, `item` |
| BuyPrice | `buy`, `buyprice`, `price` |
| SellPrice | `sell`, `sellprice` |
| WattsPrice | `watts`, `wattsprice` |
| AlternatePrice | `alternate`, `alternateprice`, `altprice` |

So `Item ID`, `item_id`, and `item-id` all work as `ItemId`.

## CSV Example

```csv
ItemId,BuyPrice,WattsPrice,AlternatePrice
1,450,20,9
2,250,,
25,,100,
```

The same data as TSV would use tabs between the values instead of commas.

```text
ItemId	BuyPrice	WattsPrice	AlternatePrice
1	450	20	9
2	250		0
25		100	0
```

## What The Preview Means

After Preview Import, the preview table groups each row into one of three statuses.

| Status | Meaning | What happens |
| --- | --- | --- |
| accepted | The row has at least one valid changed value. | KM Editor adds pending Items edits to the current edit session. |
| skipped | The row is blank or does not change anything. | Nothing is staged for that row. |
| rejected | The row has a problem. | Nothing is staged for that row, and Diagnostics explains why. |

Example preview:

| Row | Status | Record | Summary |
| --- | --- | --- | --- |
| 2 | accepted | 1 | Potion: Buy price -> 450, Watts price -> 20, Alternate price -> 9. |
| 3 | skipped | 2 | Great Ball has no changed import values. |
| 4 | rejected | bad | Row 4 needs review. |

Rejected rows are not fatal to the whole file. They just do not stage edits. Read Diagnostics, fix the file, and preview again.

## Common Mistakes

| Problem | Result | Fix |
| --- | --- | --- |
| Missing `ItemId` | The import is rejected before rows are staged. | Add an item ID column. |
| No price columns | The import is rejected before rows are staged. | Add `BuyPrice`, `SellPrice`, `WattsPrice`, or `AlternatePrice`. |
| Unknown item ID | That row is rejected. | Use an item ID that exists in the Items editor. |
| Text in a price field | That row is rejected. | Use whole numbers only. |
| Price is too high | That row is rejected. | Keep values inside the allowed range. |
| Both `BuyPrice` and `SellPrice` in one row | That row is rejected. | Keep one of them. |

## Good For

- Bulk item economy edits.
- Price passes prepared in a spreadsheet.
- Reviewing large item changes before applying.
- Making boring changes less boring, which is a noble cause.

## Notes

Spreadsheet Import intentionally starts with preview. Imported data should be checked through [[Changes and Apply]] before writing output.

If you need to edit item behavior, pouches, medicine effects, or TM/TR links, use [[Items Editor]]. Spreadsheet Import currently focuses on prices only.
