# Legends Z-A Dump Importer

Dump Importer accepts editable YAML from available Z-A Game Dump categories as well as bulk item price tables in CSV, TSV or JSON. Preview stages accepted changes for normal Changes review and never writes output directly. The price table workflow below remains supported.

## Quick Import

1. Export or prepare a table that contains existing Z-A item IDs.
2. Open **Dump Importer**. KM Editor automatically uses **Z-A Items Price Dump**.
3. Select the CSV, TSV, or JSON file and choose **Preview Import**.
4. Correct rejected rows and preview again until the accepted values are right.
5. Review the resulting Items changes in **Changes** before applying output.

## Editable YAML

Export the desired categories as YAML in [Game Dump](Legends-Z-A-Game-Dump), edit supported `values` fields and preview each changed file here. Categories include Behavior, supported Pokemon alpha configurations, Text and Scripted Bosses as well as ordinary records. Shared alpha configurations and existing boss selector rules remain enforced; reference fields do not become editable.

YAML validates the entire file before staging. An invalid entry preserves the prior session and reports its file, line, column and field. A valid reimport replaces only that document's imported batch while retaining unrelated work. Keep record IDs, source fingerprints and document identity intact. See [Editable YAML Game Dumps](Editable-YAML-Game-Dumps) for examples, limits and source recovery.

## Available Profile

The CSV, TSV and JSON profile is **Z-A Items Price Dump**, selected automatically. YAML uses the exported category schema instead. Every row needs an existing item ID and at least one editable price.

| Field | Accepted headers | Meaning |
| --- | --- | --- |
| Item ID | `id`, `item`, `itemid` | Existing item record |
| Price | `buy`, `buyprice`, `price` | Base shop price |
| Sell price | `sell`, `sellprice` | Sell value |
| Mega Shard price | `megashard`, `megashards`, `megashardprice`, `watts`, `wattsprice` | Alternate currency price |
| Colorful Screw price | `colorfulscrew`, `colorfulscrews`, `colorfulscrewprice`, `alternate`, `alternateprice` | Alternate currency price |

Header matching ignores case, spaces, underscores, and punctuation.

Price and Sell price target the same stored base value. Sell is derived with integer division:

```text
SellPrice = floor(Price / 2)
```

An odd Price is valid. If both columns are supplied, the row must satisfy that exact floor relationship. A changed Sell-only edit cannot encode odd parity and stores twice the entered Sell. If the entered Sell value already matches the displayed value, the cell is skipped and the current stored Price is preserved.

For example, this row is internally consistent after you replace the placeholder with an item ID that exists in the loaded Items workflow:

```csv
itemid,price,sellprice
<existing-item-id>,3001,1500
```

Supplying `3001` and `1501` on the same row is rejected because both columns would request different values for the same underlying price relationship. At the upper editable boundary, Price `9999999` with Sell `4999999` is valid for the same reason.

## Safe Import Flow

1. Choose the source file and preview accepted, rejected, and skipped rows.
2. Fix rejected rows in the source file and preview again if needed.
3. Review the resulting item changes before applying output.

Rejected and skipped rows are not staged. Item IDs must already exist in the loaded Items workflow.

## Data Flow And Safety

```mermaid
flowchart LR
    A["CSV, TSV, or JSON"] --> B["Parse and validate headers"]
    B -->|Invalid| C["Keep previous pending session"]
    B -->|Valid| D["Replace prior importer-owned price batch"]
    D --> E{"Validate complete row"}
    E -->|Changed and valid| F["Stage accepted row"]
    E -->|Skipped or rejected| G["No row fields staged"]
    F --> H["Changes review and apply"]
```

The importer resolves every accepted row through the active Items workflow. This keeps a manual price edit and an imported price edit on the same validation, review, and output path. It does not add missing item records or bypass an Items diagnostic.

A successfully parsed preview with valid headers replaces only the pending batch owned by the previous Items-price Dump Importer preview. Rows omitted, rejected, or returned to their source values no longer retain older hidden importer edits. Unrelated editor-owned pending changes remain. An accepted import for the same stored Price field becomes that field's pending edit rather than preserving a competing manual value. A path, read, parse, or header failure before a valid table leaves the previous pending session unchanged.

See also: [[Items Editor|Legends-Z-A-Items-Editor]], [[Game Dump|Legends-Z-A-Game-Dump]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
