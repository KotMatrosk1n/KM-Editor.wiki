# NPC Item Gift

NPC Item Gift is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It edits fixed item gifts from mapped NPC, story, and trainer events.

The base RomFS is not modified. KM Editor writes reviewed LayeredFS output after one NPC's changes are staged, reviewed, and applied inside the editor.

## What It Changes

NPC Item Gift changes the item id and quantity used by known script `AddItem` calls. Examples include story gifts from Mum, Sonia, Hop, Leon, Ball Guy, Gym Leaders, DLC characters, and other mapped NPCs.

The editor groups NPCs into categories, then shows each mapped gift instance for the selected NPC. Each gift instance has:

* A searchable item field.
* An amount field.
* A Restore NPC default button for that specific gift instance.
* Source file and diagnostics so the script being patched is visible.

```mermaid
flowchart LR
    A["Choose NPC"] --> B["Choose gift instance"]
    B --> C["Change item or amount"]
    C --> D["Stage NPC"]
    D --> E["Review in editor"]
    E --> F["Apply LayeredFS output"]
```

## One NPC At A Time

NPC Item Gift stages one NPC at a time. If you edit an item or amount and then click another NPC, KM Editor asks whether to discard the un-staged edits.

That rule is there because several gifts can live in the same AMX script file. Staging one NPC at a time keeps the change plan scoped to the known item and quantity cells for that NPC instead of treating the whole script as owned by one editor.

## Item Choices

The item field uses the searchable item picker.

KM Editor filters the list to real Sword and Shield item names. It hides generated fallback names, unknown placeholders, dummy entries, and `None`.

`None` is not offered for NPC item gifts because the mapped gift calls are real item grants. Writing item id `0` would not be a safe "give nothing" option for these script cells.

When Royal Candy is installed, NPC Item Gift also hides Royal Candy's reserved item and the reserved Exp. Candy XL slot so those ownership rules stay separate.

## Target Files

NPC Item Gift writes mapped AMX script files under:

```text
romfs/bin/script/amx/
```

Each mapped gift has owned code cells for:

* Quantity.
* Item id.
* Confirmed companion result or helper values for mapped main event gifts that route the reward through nearby script cells.

KM Editor reads the current script from base or LayeredFS output, patches only those owned cells, and preserves unrelated cells in the same AMX file. Packed AMX constants are handled so the editor can read and write the script values without flattening unrelated opcode shape.

## How The AMX Mapping Works

Sword and Shield event scripts store this logic as AMX bytecode. KM Editor is not decompiling the whole script into source and rebuilding it. For fixed gifts, the mapped flow is much smaller: the script pushes a quantity, pushes an item id, then calls the item grant native.

Simplified example:

```text
cell 8556: push 1        // quantity
cell 8557: push 337      // item id
cell 8558: call AddItem
```

If the gift is changed, KM Editor only patches the known value cells:

```text
Before
cell 8556: push 1
cell 8557: push 337
cell 8558: call AddItem

After
cell 8556: push 5
cell 8557: push 50
cell 8558: call AddItem
```

The script still follows the same path and calls the same native. Only the item and amount feeding that call change.

## How Gifts Are Mapped To NPCs

The mapping starts from AMX scripts that use the item grant native. For each candidate call, the surrounding AMX cells are checked for the constants feeding the call. The item id is resolved against the item table, then the matching message and event context are checked so the row points at the right NPC, story moment, or trainer reward.

For trainer related rewards, the mapping also checks nearby battle setup where available. A safe mapped row needs the script flow, item id, quantity, dialogue, and event context to agree.

Some story rewards use nearby helper or result cells in addition to the direct `AddItem` values. Those cells are patched only when they are explicitly mapped for that gift, such as the confirmed Sonia and Hop main event rewards.

That filtering is important. Some scripts pass item looking numbers through helpers or dynamic reward tables. NPC Item Gift leaves those out until their helper or table shape is mapped well enough to patch safely.

## Sword And Shield Support

Sword and Shield share most mapped gifts, but some gifts are version specific. NPC Item Gift resolves definitions for the selected game, including version specific leaders and Leon's starter based Motostoke gift.

If the selected game and files do not match, or a required AMX script cannot be read, staging is blocked with diagnostics instead of guessing.

## Restore NPC Default

Each gift card has its own Restore NPC default button. It restores the vanilla item and amount for that specific gift instance only.

For example, restoring Mum in Postwick does not restore Mum at Wedgehurst Station.

Restore NPC default still goes through stage, review, and apply. It writes the mapped cells back to vanilla values and does not delete unrelated edits from the same AMX file.

## What It Does Not Cover

NPC Item Gift covers fixed script item grants that have been mapped and proven. It does not cover:

* Random battle rewards.
* Battle facility reward pools.
* Dynamic reward tables.
* Gift Pokemon data.
* Shiny flags.
* Unmapped scripts.

Those need their own editors or research paths.

## Troubleshooting

If an NPC is missing, that gift may not be a fixed mapped `AddItem` call yet.

If the item dropdown seems shorter than the Items editor list, that is expected. NPC Item Gift hides unsafe placeholder entries and reserved Royal Candy choices.

If staging is blocked, check the diagnostics. The usual causes are a missing AMX script, an unsupported script cell shape, a mixed game project, or a staged NPC Item Gift edit already waiting for review.
