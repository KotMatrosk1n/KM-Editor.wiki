# Legends Z-A Fashion Catalog

Fashion Catalog edits existing clothing, dress-up groups, hair and makeup entries, and shop or salon lineup references. Open it under **Tools**. It changes catalog data; it does not unlock a player's wardrobe or create new clothing assets.

## How To Use It

1. Validate a Legends Z-A project with its required data support and a separate Output Root.
2. Open **Tools > Fashion Catalog**, select the catalog, and find the exact existing row.
3. Select a writable field and choose a value supported by the loaded catalogs.
4. Stage the field, then inspect the pending rows and targets in [[Changes and Apply]].
5. Apply the reviewed output and reload the catalog to confirm the effective value.

Use the physical row and source context when names are ambiguous. A display label helps identify an item but does not replace its stored identity.

## Clothing Fields And Ownership

| Field | Meaning and write boundary |
| --- | --- |
| Price | The clothing item's stored purchase price. This is separate from its position in a category. |
| Category position | The menu position within that clothing category. It remains read only because reordering requires coordinated changes that avoid duplicate positions. |
| Catalog group, category, and color-variant codes | Stored classification and allocation values. These remain read only. |
| Footwear subtype | Available only for footwear rows in catalog group 7. It accepts source-proven styles from the current catalog, such as Sneakers, Boots, or Loafers when present. |
| Model, variant, and color references | Existing catalog relationships exposed through bounded selectors. Unproven meanings remain stored identities rather than invented labels. |

A numeric value reused in different categories is not necessarily a global ID. In particular, changing category position to imitate a price edit would alter menu allocation rather than purchase cost, which is why those fields have distinct semantics and permissions.

## Catalog Sources

Paths below are relative to RomFS. The current output layer takes precedence over the clean base source when a supported output copy is present.

| Data | Virtual source |
| --- | --- |
| Dress-up items and groups | `world/exl/dress_up_data/dress_up_data/dress_up_data.bin` |
| Hair and makeup | `world/exl/hair_make_data/hair_make_data/hair_make_data.bin` |
| Dress-up shop identity and metadata | `world/exl/shop/shop/shop_dressup.bin` |
| Dress-up lineup entries | `world/exl/shop/shop_dress_up_lineup/shop_dress_up_lineup.bin` |
| Salon lineup entries | `world/exl/shop/shop_hair_make_lineup/shop_hair_make_lineup.bin` |

Clothing and salon lineup edits replace an existing item reference with an eligible loaded item. They preserve shop identity, activation metadata, lineup count, conditions, and unexposed data. Creating catalog rows and growing lineups remain unsupported.

## Worked Examples

To change an existing clothing item's cost, select that exact row, choose **Price**, enter the intended amount, and stage it. Review should identify the catalog data that owns the price. The category and menu position stay unchanged; the edit does not make the item appear in a shop that does not already list it.

To replace an item in an existing dress-up shop lineup, select the lineup row and choose an eligible item from the loaded catalog. The replacement changes that entry's item reference while keeping the lineup length and activation rules. Replacing a reference is not the same as adding a new shop slot.

## Limits And Recovery

Every edit is bound to the exact source and physical row. Invalid references, unsupported fields, or stale source metadata block staging or Review. Older pending edits that cannot be interpreted safely must be recreated using the current field controls; they are not silently redirected to a newly identified field.

Friendly labels use the loaded dress-up name and group relationships or stored hair and makeup label keys. Missing or ambiguous labels do not expand write permissions. Catalog editing also does not prove runtime availability, save unlock state, or compatibility of unrelated model replacements.

Related: [[Legends Z-A Overview]], [[Game Tools]], [[Editing Workflow]], and [[Changes and Apply]].
