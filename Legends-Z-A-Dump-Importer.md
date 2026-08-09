# Legends Z-A Dump Importer

Dump Importer previews bulk item price changes from CSV, TSV, or JSON, then sends accepted rows to the normal Changes review. It never writes output directly.

## Quick Import

1. Export or prepare a table that contains existing Z-A item IDs.
2. Open **Dump Importer** and choose **Z-A Items Price Dump**.
3. Select the CSV, TSV, or JSON file and preview it.
4. Correct rejected rows, preview again, and stage only when the accepted values are right.
5. Review the resulting Items changes in **Changes** before applying output.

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

For example, this row is internally consistent after you replace the placeholder with an item ID that exists in the loaded Items workflow:

```csv
itemid,price,sellprice
<existing-item-id>,3000,1500
```

Supplying `3000` and `1400` on the same row is rejected because both columns would request different values for the same underlying price relationship.

## Safe Import Flow

1. Choose the source file and the Z-A Items Price Dump profile.
2. Preview accepted, rejected, and skipped rows.
3. Fix rejected rows in the source file and preview again if needed.
4. Stage only when the preview matches your intent.
5. Review the resulting item changes before applying output.

Rejected and skipped rows are not staged. Item IDs must already exist in the loaded Items workflow.

## Data Flow And Safety

```mermaid
flowchart LR
    A["CSV, TSV, or JSON"] --> B["Header normalization"]
    B --> C["Item ID and price checks"]
    C --> D["Accepted rows"]
    C --> E["Rejected or skipped rows"]
    D --> F["Normal Items pending changes"]
    F --> G["Changes review and apply"]
    E --> H["No staged write"]
```

The importer resolves every accepted row through the active Items workflow. This keeps a manual price edit and an imported price edit on the same validation, review, and output path. It does not add missing item records or bypass an Items diagnostic.

See also: [[Items Editor|Legends-Z-A-Items-Editor]], [[Game Dump|Legends-Z-A-Game-Dump]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
