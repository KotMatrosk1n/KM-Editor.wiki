# Legends Z-A Dump Importer

Dump Importer previews bulk item price changes from CSV, TSV, or JSON, then sends accepted rows to the normal Changes review. It never writes output directly.

## Available Profile

The current profile is **Z-A Items Price Dump**. Every row needs an existing item ID and at least one editable price.

| Field | Accepted headers | Meaning |
| --- | --- | --- |
| Item ID | `id`, `item`, `itemid` | Existing item record |
| Price | `buy`, `buyprice`, `price` | Base shop price |
| Sell price | `sell`, `sellprice` | Sell value |
| Mega Shard price | `megashard`, `megashards`, `megashardprice`, `watts`, `wattsprice` | Alternate currency price |
| Colorful Screw price | `colorfulscrew`, `colorfulscrews`, `colorfulscrewprice`, `alternate`, `alternateprice` | Alternate currency price |

Header matching ignores case, spaces, underscores, and punctuation.

Price and Sell price target the same stored base value. Prefer supplying only one. If both values are changed in the same row, Price must equal twice Sell price.

## Safe Import Flow

1. Choose the source file and the Z-A Items Price Dump profile.
2. Preview accepted, rejected, and skipped rows.
3. Fix rejected rows in the source file and preview again if needed.
4. Stage only when the preview matches your intent.
5. Review the resulting item changes before applying output.

Rejected and skipped rows are not staged. Item IDs must already exist in the loaded Items workflow.

See also: [[Items Editor|Legends-Z-A-Items-Editor]] · [[Game Dump|Legends-Z-A-Game-Dump]] · [[Changes and Apply]] · [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
