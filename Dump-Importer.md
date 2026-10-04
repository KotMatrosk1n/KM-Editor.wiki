# Dump Importer

Dump Importer accepts editable YAML Game Dumps and supported CSV, TSV or JSON item price files. It stages accepted changes into the normal session without writing output. This shared page covers Sword and Shield plus Scarlet and Violet; Legends Z-A uses [Legends Z-A Dump Importer](Legends-Z-A-Dump-Importer). YAML categories follow their exported game identity, while price tables use the selected game's automatic Items price profile.

## Before You Start

Validate a writable project and keep the source file outside the Output Root. Preview does not write output, but accepted rows join the current pending session.

## How To Use It

1. Open **Tools > Dump Importer**.
2. Browse to an exported `.yaml` or `.yml` file, or a supported `.csv`, `.tsv` or `.json` price table.
3. Choose **Preview Import**.
4. Review accepted, skipped, and rejected rows plus diagnostics.
5. Continue to [[Changes and Apply]] for accepted edits.

There is no separate Stage action. A successful preview stages its accepted changes for review in Changes. YAML validates the entire selected file before replacing its prior imported batch. One invalid YAML entry keeps the complete previous session. Price tables instead accept or reject complete rows after the file and headers pass validation.

## YAML Records And Reimports

Edit the exported `values` fields while retaining the header, record IDs, source fingerprints and `read_only` context. Errors include the filename, one based line and column, and full field path. Large exports split at record boundaries; import each changed part separately.

Each `document_id` owns its prior imported batch independently of the semantic editor owner. Reimporting that document replaces its previous imported changes, preserving other documents and unrelated manual fields. Returning a field to its original value or omitting it removes that document's prior imported edit; it does not delete a game record. Source changes require a fresh export. See [Editable YAML Game Dumps](Editable-YAML-Game-Dumps) for category specific conflicts and a worked format example.

## Price Table Preview Pipeline

Preview separates table validation, row checks, and staging. A file that parses successfully can still contain rows that do not satisfy the selected game's Items-price rules.

```mermaid
flowchart LR
    A["CSV, TSV, or JSON"] --> B["Parse and validate headers"]
    B -->|Invalid| C["Keep previous pending session"]
    B -->|Valid| D["Remove prior Dump Importer price batch"]
    D --> E{"Validate each row"}
    E -->|Changed and valid| F["Stage current accepted row"]
    E -->|Blank or unchanged| G["Skip"]
    E -->|Invalid or conflicting| H["Reject complete row"]
    F --> I["Current pending edit session"]
```

This diagram describes the CSV, TSV and JSON price path. YAML uses the broader category schemas documented in [Editable YAML Game Dumps](Editable-YAML-Game-Dumps), with stable record identities, exact source checks and whole file admission. Neither path can create arbitrary records or bypass the owning editor's validation.

## Supported Item Price Profiles

Every current Items-price profile needs an `ItemId` column and at least one supported price column. A row is accepted only when it contains at least one valid changed value. Header matching ignores capitalization and non-letter separators such as spaces, hyphens, and underscores.

| Game family | Canonical price columns | Important rule |
| --- | --- | --- |
| Sword and Shield | `BuyPrice`, `SellPrice`, `WattsPrice`, `AlternatePrice` | Buy and Sell share one stored value. When both are supplied, `SellPrice = floor(BuyPrice / 2)`. |
| Scarlet and Violet | `BuyPrice`, `SellPrice`, `WattsPrice` | Buy and Sell share one stored value and use the same floor rule. |
| Legends Z-A | `Price`, `SellPrice`, `MegaShardPrice`, `ColorfulScrewPrice` | `BuyPrice`, `WattsPrice`, and `AlternatePrice` are supported aliases. See [[Legends Z-A Dump Importer]]. |

`id`, `itemid`, and `item` are accepted aliases for `ItemId`. Sword and Shield also accepts `Buy` or `Price`, `Sell`, `Watts`, and `Alternate` or `AltPrice`. Scarlet and Violet also accepts `Buy` or `Price`, `Sell`, and `BP`, `BPPrice`, or `Watts`. Legends Z-A also accepts `BuyPrice`, `WattsPrice`, and `AlternatePrice` as described on its importer page. Blank cells are ignored. Values outside the selected game's editable range are rejected during preview.

Buy and Sell are two views of one stored price. Sell is derived with integer division:

```text
SellPrice = floor(BuyPrice / 2)
```

An odd Buy price is valid, so Buy `451` displays Sell `225`. When an import row supplies both columns, that exact floor relationship must hold. A changed Sell-only edit cannot encode whether the original Buy price was even or odd, so it stores twice the entered Sell. An unchanged Sell-only value is skipped and preserves the current stored Buy value, including odd parity.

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
    "BuyPrice": 451,
    "SellPrice": 225
  }
]
```

Header normalization affects spelling, not meaning. `buy_price`, `Buy Price`, and `BUY-PRICE` all match `BuyPrice`; an unknown column does not become editable merely because its name resembles a known field.

### Worked Preview

Using the CSV above against a project where item 1 already costs 450 produces a skipped row for item 1. If item 2 currently costs 300, its `250` and `125` values form a consistent pair and can be accepted. A row with Buy `451` and Sell `225` is also valid. Buy `451` with Sell `226` is rejected because both values claim the same stored relationship but disagree. At the shared Sword/Shield and S/V upper boundary, Buy `999999` with Sell `499999` is valid.

Accepted means ready to join the pending session, not written. Open Changes, review the item identities and output targets, then apply through the normal workflow.

## Price Table Output And Safety

Accepted rows stage only valid changed values. Blank or unchanged rows are skipped. A rejected row stages none of its fields and explains the problem in Diagnostics.

A successfully parsed preview with valid headers is a replacement snapshot for Dump Importer's own Items-price batch. KM Editor removes only the pending price edits owned by the previous Dump Importer preview, then stages the current accepted rows. Rows removed from the file, rejected in the new preview, or changed back to their source values no longer leave hidden edits from an older preview. Pending changes created manually in an editor, including unrelated fields on the same item, remain in the session. An accepted import that targets the same stored price field becomes that field's pending edit, so it is not treated as unrelated work.

If path, read, parse, or header validation fails before a valid table exists, KM Editor leaves the entire previous pending session unchanged.

## Common Problems Or Limits

- **You cannot choose a profile:** this is intentional. Confirm the selected game; its current Items-price profile is automatic.
- **Every row is skipped:** values may match the project or contain no editable columns.
- **Rows are rejected:** check headers, IDs, ranges, and duplicate fields.
- **A Game Dump category cannot be imported:** use its editable YAML export. Technical CSV, TSV and JSON imports remain limited to the supported price profile.

Related: [[Game Dump]], [[Sword and Shield Items Editor|Items-Editor]], [[Scarlet and Violet Items Editor|Scarlet-and-Violet-Items-Editor]], [[Legends Z-A Dump Importer]], [[Changes and Apply]], [[Error Codes And Diagnostics]]
