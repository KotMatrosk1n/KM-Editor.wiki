# Dump Importer

This Legends Z-A page covers the Z-A Dump Importer profile available in 2.0.0.

Dump Importer previews CSV, TSV, or JSON files and stages accepted rows into the normal Changes flow. It does not write output directly.

## Available Profile

| Profile | Target | Source | What it edits |
| --- | --- | --- | --- |
| Z-A Items Price Dump | Items | CSV, TSV, or JSON | Item base price, sell price, Mega Shard price, and Colorful Screw price |

## Required Fields

The profile needs an item ID and at least one editable price value.

| Field | Required | Value | Notes |
| --- | --- | --- | --- |
| ItemId | Yes | Existing item ID | The item must already exist in the loaded Items workflow. |
| Price | No | Integer | New base shop price. |
| SellPrice | No | Integer | Writes the same underlying base price row value as Price. |
| MegaShardPrice | No | Integer | New Mega Shard price. |
| ColorfulScrewPrice | No | Integer | New Colorful Screw price. |

Do not put both `Price` and `SellPrice` in the same row. They target the same stored value.

## Header Names

CSV and TSV headers are forgiving. Spaces, underscores, and punctuation are ignored, and matching is not case sensitive.

| Wanted field | Accepted headers |
| --- | --- |
| ItemId | `id`, `item`, `itemid` |
| Price | `buy`, `buyprice`, `price` |
| SellPrice | `sell`, `sellprice` |
| MegaShardPrice | `megashard`, `megashards`, `megashardprice`, `watts`, `wattsprice` |
| ColorfulScrewPrice | `colorfulscrew`, `colorfulscrews`, `colorfulscrewprice`, `alternate`, `alternateprice` |

## Flow

```mermaid
flowchart LR
    A["CSV, TSV, or JSON"] --> B["Preview Import"]
    B --> C["Accepted rows"]
    C --> D["Changes"]
    D --> E["Review and apply"]
```

## Notes

Rejected rows are not staged. Fix the source file, preview again, and apply only after the preview looks right.
