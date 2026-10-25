# Legends Arceus Economy And Research

Use Items, Crafting, Shops, Pokemon Drops, and Research to change supported economy records and progression requirements. These editors change game rules, not money, inventory, or completed research in a save.

## How To Use It

Validate PLA 1.1.1, open the matching editor, choose an existing row, and Start Editing. Inspect its related records and protected fields, Stage, then Review and Apply. Loose economy tables do not need the compression support runtime.

## Items

Items exposes purchase price, merit price, and maximum quantity for supported item identities. Ordinary price accepts 0 through 999,999, merit price 0 through 65,535, and maximum quantity 1 through 999. Protected item categories retain their original restrictions.

The source is `bin/pml/item/item.dat`. Its item index is preserved, so editing an existing price does not create a new item or change its identity. Related recipes, inventories, and drops help identify consumers of that item.

## Crafting

Recipes in `bin/appli/table/making/makelist.bin` contain a result item and quantity plus four ingredient/quantity pairs. Result quantity is 1 through 999; ingredient quantities can be 0 through 999 and must agree with their item selections.

For example, changing one supported recipe's result quantity does not unlock it earlier or change every recipe that uses the same ingredient. Unlock conditions, record membership, and protected special recipes remain intact.

## Shops And Ginkgo

Ordinary shops edit item references in existing lineup slots under `bin/appli/shop/bin/ha_shop_data.bin`. Set the item's ordinary price in Items rather than assuming each shop slot owns a separate price.

The Ginkgo tab edits supported existing inventory item, quantity, and price values in `bin/event/event_progress/ginkgo/ginkgo_item.bin`. Prices are 0 through 65,535. Selection links in `ginkgo_item_table.bin`, unlock conditions, special bundles, and unsupported rewards remain protected.

A Ginkgo inventory record may have several selection consumers. Changing the record changes those consumers, not a newly created independent stock entry.

Offer names resolve from their script text references. Ordinary offers show their contents, while scripted rewards retain their event meaning instead of appearing as empty item slots. A readable reward name does not make a protected script reward editable. Draft and Pending indicators describe changes in the selected inventory.

## Pokemon Drops

`bin/pokemon/data/poke_drop_item.bin` stores regular and rare item choices and their chances. Each chance accepts 0 through 100; these are separate fields, not a single normalized selection table. The editor does not force their sum to 100.

Drop records can be shared by multiple Pokemon. Check the related species before changing a shared row. An edit to a shared drop record affects every linked consumer; it does not silently split the record into independent copies.

## Research And Ranks

Supported research tasks in `bin/appli/pokedex/res_table/pokedex_research_task_table.bin` expose existing milestone thresholds, points, and bonus points. Task identities, target Pokemon, move/type conditions, and protected task layouts remain fixed. Inactive milestones remain protected rather than becoming new task steps.

Task descriptions identify the required move or type when that condition is mapped. For example, changing a milestone for a task requiring a particular move does not replace the required move itself. The description helps distinguish those stored roles before staging a threshold change.

Rank requirements are in `bin/appli/pokedex/res_table/pokedex_rank_table.bin`. Supported required points accept 0 through 999,999; the initial rank is protected. Changing a requirement does not directly award a rank or rewrite saved task completion.

## Preservation And Restoration

The writer validates complete records, retains unrelated fields and rows, and combines compatible files in the normal PLA transaction. Base restoration targets the selected supported data rather than discarding the whole output folder. Failed writes roll back, and changes after Review require another Review.

Bag expansion and charm seller prices are script controls in [Gameplay Rules](Legends-Arceus-Weather-And-Gameplay-Rules#bag-expansion-and-charm-prices), not ordinary shop inventory prices.
