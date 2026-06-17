# Dynamax Adventures

Dynamax Adventures is an Advanced Editor for Pokemon Sword and Pokemon Shield projects. It can inspect the Max Lair Adventure Pokemon table, stage row based edits, plan rental and route seeds, and write the matching LayeredFS output after review.

DA is not a normal "change one table and go have a snack" editor. The game reads the loose Adventure table, mirrors part of that table inside `exefs/main`, builds route Pokemon wrappers, carries selected Pokemon through session objects, and then validates more state during launch. The Max Lair is a tiny bureaucracy with a battle arena attached.

The practical result:

- Normal route Adventure Pokemon can be edited safely inside the proven rules below.
- Species, form, and Gigantamax edits need both the Adventure table and `exefs/main`.
- Sword and Shield 1.3.2 are both covered for the supported identity mirror path.
- Moves, ability roll, level, and IV generation values are table only edits when the Pokemon identity is otherwise safe.
- Final boss editing is still blocked. The current boss target patch idea has static proof, but its first live candidate froze during the save before DA.

## Current Status

| Area | Status | Notes |
| --- | --- | --- |
| Inspect DA table | Supported | Reads `underground_exploration_poke.bin` from base or LayeredFS output. |
| Normal route species and form edits | Supported with limits | Requires safe normal replacement species and `exefs/main` mirror output. |
| Normal route Gigantamax edits | Supported with limits | Treated as part of the identity path, so it uses the same validator mirror patch. |
| Sword and Shield ExeFS mirrors | Supported for 1.3.2 | Shield uses the same DA summary offset and shifted validator sites. |
| Normal route moves | Supported with limits | New moves must be legal for the selected species, form, and level. |
| Normal route ability roll | Supported with row layout limits | Ability roll values are `0`, `1`, or `2`, with `0` as the first roll. Some rows can only keep `0` because the field is omitted from that FlatBuffer row. |
| Normal route level | Supported | Levels are clamped to `1..100`. Vanilla normal rows are level `65`. |
| Normal route IV generation | Supported | Guaranteed IV count and fixed IV overrides are row based generation data. |
| Seed planning | Supported for rentals and normal route encounters | The seed selects row indexes. It does not directly encode species. |
| Save seed writing | Supported when a valid save path is configured | Writes `KMaxLairRentalChoiceSeed` after checksum verification and backup. |
| Boss species, boss moves, boss level, boss IVs | Blocked | Boss route target and metadata surfaces are not proven safe in live testing yet. |
| Ball, version, shiny, capture flag, story gate, OT gender | Blocked | These overlap progression, capture, display, and session behavior. |
| Route and session data | Blocked | Those fields are runtime projections, not simple row edits. |

## Quick Safety Matrix

| Edit type | Writes DA table | Writes `exefs/main` | Live result | Limitation |
| --- | --- | --- | --- | --- |
| Magmar row to Magmortar | Yes | Yes | Passed | Replacement must be in the safe normal species class. |
| Legal custom moves on that Magmortar row | Yes | No extra mirror beyond identity output | Passed | Moves must be legal for the edited Pokemon. |
| Ability roll change | Yes | No extra mirror beyond identity output | Passed | Values are `0..2` when the selected row can store the ability field. Omitted field rows only allow `0`. |
| Level change | Yes | No extra mirror beyond identity output | Passed | Values are `1..100`. |
| Guaranteed IV count change | Yes | No extra mirror beyond identity output | Passed | Stored through the HP IV sentinel. |
| Fixed Attack IV override | Yes | No extra mirror beyond identity output | Passed | Fixed IVs use normal row override fields. |
| Dusk Mane Necrozma or base Necrozma as a normal route Pokemon | Yes | Yes | Failed | Special, legendary, boss, and fusion classes are not safe normal replacements. |
| Full table rebuild with changed moves | Yes | Sometimes | Failed or contaminated | Rebuilt FlatBuffers expand omitted defaults and are not accepted as a safe source shape. |
| Articuno target species remap to Mewtwo | No | Yes | Failed, froze during the save before DA | Current boss branch and stub method is unsafe. |

## Editing Flow

```mermaid
flowchart LR
    A["Open Dynamax Adventures"] --> B["Pick row"]
    B --> C["Edit supported fields"]
    C --> D["Stage Install"]
    D --> E["Review in DA"]
    E --> F["Apply from DA"]
    F --> G["Write LayeredFS output"]
```

Stage and apply one Pokemon at a time. That keeps the selected row, table layout, and executable mirrors aligned. It is a little fussy, yes, but this is the Max Lair. The paperwork is part of the dungeon.

Identity edits should show two outputs during review:

| Output | Why it appears |
| --- | --- |
| `romfs/bin/appli/chika/data_table/underground_exploration_poke.bin` | The Adventure row itself changed. |
| `exefs/main` | The hardcoded DA summary and validator mirror branches must agree with the row identity. |

Scalar edits such as moves, ability roll, level, and IVs should not create a new `exefs/main` on their own. If a scalar only change wants to patch the executable, something is wearing a fake mustache.

## What The Editor Shows

The editor reads Adventure Pokemon records from:

```text
romfs/bin/appli/chika/data_table/underground_exploration_poke.bin
```

Mapped row fields include:

- Species and form.
- Level.
- Ball.
- Ability roll.
- Gigantamax state.
- Game version gate.
- Shiny roll.
- Single capture flag.
- Story progress gate.
- OT gender.
- Four move slots.
- Guaranteed perfect IV count.
- Fixed IV overrides.
- Source provenance and vanilla restore state.

Ability choices are filtered by the selected row's table layout. If a hidden ability or second ability is missing from the dropdown, it does not always mean that the Pokemon cannot have that ability. It can mean that this specific DA row does not store the `Ability` field and KM Editor is hiding choices that would require a FlatBuffer rebuild.

## Why DA Is Different

The seed, table, executable mirrors, and runtime records all matter. A seed is a route chooser, not a magic Pokemon receipt.

```mermaid
flowchart TD
    Seed["KMaxLairRentalChoiceSeed"] --> Rows["Chosen rental and normal route row indexes"]
    Rows --> Table["Adventure table row"]
    Table --> Builder["0x15DD330 row to Pokemon wrapper"]
    Builder --> RouteBuffer["Generated route buffer"]
    RouteBuffer --> Selected["Selected Pokemon wrapper"]
    Selected --> Owner["Owner/session SelectPokemon body"]
    Owner --> Launch["Battle and launch objects"]

    Table --> Summary["Hardcoded summary in exefs/main"]
    Summary --> Validators["Local/Nest/Dai validator branches"]
    Validators --> Launch

    Source["gpoke selected command source"] --> Objects["Selected command objects 1..5"]
    Objects --> Obj2["Object 2 launch blob"]
    Objects --> Obj4["Object 4 route/hash blob"]
    Obj4 --> RouteHash["Selected manager route/hash records"]
    Obj2 --> Launch
    RouteHash --> Launch

    RouteBuffer -. "must agree" .- Objects
    Selected -. "must agree" .- RouteHash
    Table -. "must agree" .- Summary
```

The loose table is necessary, but it is not the whole story. The current safe path works because the game still builds the Pokemon wrapper from the edited row, while the executable mirrors stop the identity checks from rejecting the changed Pokemon.

## Proven Normal Route Rules

Normal route rows are rows `0..225`. Boss rows start at row `226`.

A new normal route replacement is allowed only when all of these are true:

- Species is in the verified range `1..898`.
- Species has its own Sword/Shield personal record and is present in game.
- Resolved personal record form is `0`.
- Requested form is `0`, unless the row is preserving its original vanilla species/form.
- Species can Dynamax.
- Species/form is not already used by another normal DA row.
- Species/form is not used by a vanilla boss row.
- Species is not legendary, mythical, Ultra Beast, Type: Null family, Cosmog family, Poipole family, Meltan family, battle fusion family, or other special category species.

The current conservative Sword safe normal list contains `362` form 0 candidates.

Examples that are in the safe class:

- Charizard.
- Dragonite.
- Tyranitar.
- Electivire.
- Magmortar.

Examples that are intentionally excluded:

| Pokemon | Why excluded |
| --- | --- |
| Magmar | Already exists in vanilla normal DA rows. |
| Dunsparce | Already exists in vanilla normal DA rows. |
| Type: Null | Special category. |
| Cosmog and Cosmoem | Special category. |
| Necrozma | Boss and special category. |
| Dusk Mane Necrozma | Battle fusion category. |
| Poipole | Special category. |
| Meltan and Melmetal | Special category. |
| Regidrago | Boss and special category. |
| Palkia | Boss category. |

The safe list checks the replacement species' own personal record. It does not use a hatch species collapsed list, because that would incorrectly exclude evolved Pokemon such as Magmortar.

## Moves

Moves are row based generation data, but they still need guardrails.

Current rules:

- All four move slots must stay populated for edited Pokemon.
- A new move must be usable in Sword/Shield move data.
- A new move must be learnable by the selected species/form at the edited level through level up, TM, TR, type tutor, or Armor tutor data.
- Exact vanilla DA exceptions are preserved only when the row keeps the same vanilla species/form, slot, and sufficient level.
- Exact vanilla zero move slots are preserved only for unchanged vanilla rows such as Ditto's empty slots.

Live proof:

- Row 50 Magmar to Magmortar worked with vanilla moves.
- The same edited Magmortar row also worked with `Flamethrower`, `Thunderbolt`, `Psychic`, and `Focus Blast`.
- That move set is legal for Magmortar in Sword/Shield because the needed moves are level up or TR compatible.

Important caveat:

The old custom move failure was not clean move evidence. That artifact had a rebuilt table shape and also changed ability roll. The clean in place custom move candidate passed live testing.

Known vanilla move exceptions:

| Row | Pokemon | Slot | Move | Meaning |
| --- | --- | ---: | --- | --- |
| `55` | Lanturn | `0` | Water Pulse | Vanilla DA exception. |
| `57` | Xatu | `1` | Simple Beam | Vanilla DA exception. |
| `59` | Azumarill | `0` | Aqua Jet | Vanilla DA exception. |
| `70` | Octillery | `3` | Acid Spray | Vanilla DA exception. |
| `75` | Comfey | `2` | After You | Vanilla DA exception. |
| `80` | Pelipper | `2` | Wide Guard | Vanilla DA exception. |
| `87` | Roselia | `1` | Extrasensory | Vanilla DA exception. |
| `87` | Roselia | `3` | Life Dew | Vanilla DA exception. |
| `103` | Ditto | `1..3` | `0` | Vanilla empty slots. |
| `125` | Mimikyu | `3` | Curse | Vanilla DA exception. |
| `229` | Mewtwo | `2` | Recover | Vanilla DA exception. |
| `263` | Necrozma | `3` | Autotomize | Vanilla DA exception. |

## Ability, Level, And IVs

These fields are built by the native row to wrapper path at `0x15DD330`.

| Field | Vanilla behavior | Supported edit rule | Live result |
| --- | --- | --- | --- |
| Ability roll | Values are `0`, `1`, or `2`, with `0` as the first roll. Row 50 Magmar uses `2`. | Normal rows accept only values that can be written in place for that row. Boss rows remain blocked. | Passed. |
| Level | Normal rows are `65`. Boss rows are `70`. | Normal rows accept `1..100`. | Passed. |
| Guaranteed perfect IV count | Every vanilla row starts at five guaranteed IVs through HP sentinel `-5`. | Normal rows can change the guaranteed count. | Passed with six guaranteed IVs. |
| Fixed IV overrides | Vanilla Attack, Defense, Sp. Atk, Sp. Def, and Speed overrides are `-1`, meaning random. | Normal rows can set fixed overrides such as Attack IV `31`. | Passed. |

Level participates in move legality. If a level edit drops the row below the vanilla level, the row no longer gets to keep a vanilla exception move unless that move is otherwise legal at the new level.

Ability layout is separate from Pokemon ability legality. A Pokemon can legally have a hidden ability while the selected DA row still cannot safely store ability value `2`. In that case the editor hides the unsafe value instead of letting Review fail later. Rows that already materialize the `Ability` field can still expose nondefault slots, including hidden ability value `2`.

## Seed Planning And Save Writing

The DA seed controls which row indexes appear as rentals and normal route encounters. It does not select the final boss and it does not directly encode Pokemon identity.

The save block key is:

```text
KMaxLairRentalChoiceSeed = 0x0D74AA40
```

KM Editor can inspect or write that seed when a valid Sword/Shield save file is configured. The writer:

1. Reads the save as a Sword/Shield save.
2. Verifies checksums.
3. Reads the old seed.
4. Writes the new seed to `KMaxLairRentalChoiceSeed`.
5. Writes a temporary save.
6. Reads the temporary save again and verifies checksum plus seed.
7. Replaces the original save and keeps a backup.
8. Reads the final save again for one more verification pass.

Seed prediction uses the active Adventure table, so an edited row is predicted as its edited Pokemon. That is why row identity edits and seed planning belong together.

Prediction outline:

```mermaid
flowchart TD
    A["64 bit seed"] --> B["Xoroshiro route RNG"]
    B --> C["Create rental picks"]
    C --> D["Create normal encounter picks"]
    D --> E["Mersenne Twister row pool shuffle"]
    E --> F["Reject duplicate species/forms"]
    F --> G["Return visible row positions"]
```

Important seed limits:

- Seed search can require normal route rows.
- Seed search rejects boss rows because boss rows are not selected by `KMaxLairRentalChoiceSeed`.
- Prediction warns about required rows outside the loaded table.
- If the edited row is not selected by the seed, you will not see the edited Pokemon. The game is not ignoring you; it is selecting a different row.

## Table Layout And Rebuild Safety

The vanilla Sword DA table has:

| Property | Value |
| --- | ---: |
| Byte length | `23296` |
| Rows | `273` |
| Normal rows | `226` |
| Boss rows | `47` |
| Distinct normal species/forms | `226` |
| Distinct boss species/forms | `47` |

The FlatBuffer layout intentionally omits default fields. For example:

- `IsSingleCapture` is present only on boss rows.
- `Form` is present only on rows that need it.
- `Ability` is present on some rows.
- Ditto omits three move slots.

Full record rebuilds can expand those omitted defaults, turning a `23296` byte table into a larger table such as `38248` bytes. That larger table can still parse, which is rude, but it is not treated as safe source material.

Current rule:

- Write row edits in place.
- Preserve FlatBuffer field presence.
- Preserve the vanilla table byte length for supported edits.
- Keep omitted default fields omitted unless the value stays at the safe default.
- Hide DA ability choices that would require adding a missing field to the selected row.
- Reject edits that are not restores when a layered DA table has a byte length different from the vanilla table.
- Allow restore to vanilla from a mismatched table so bad generated output can be removed.

## ExeFS Mirror Details

Identity edits require `exefs/main` because the game has a hardcoded DA summary and validator branches.

The supported Sword and Shield 1.3.2 mirror is:

| Surface | Sword offset | Shield offset | Length | Purpose |
| --- | ---: | ---: | ---: | --- |
| Hardcoded DA summary | `main.ro+0x00774054` | `main.ro+0x00774054` | `entryCount * 0x06` | Mirrors single capture, species, form, and shiny roll summary fields. |

Each summary entry is six bytes:

| Byte range | Meaning |
| --- | --- |
| `+0x00` | `IsSingleCapture`, `1` or `0`. |
| `+0x01` | Padding, written as `0`. |
| `+0x02..+0x03` | Species as signed little endian `i16`. |
| `+0x04` | Form as signed `i8`. |
| `+0x05` | Shiny roll as signed `i8`. |

The earlier bad mirror offset was `main.ro+0x00775054`, which is exactly `0x1000` too far. Both the verifier and patcher were wrong at the same time, a lovely little conspiracy. The corrected offset is `main.ro+0x00774054`.

Identity edits also NOP the known Local/Nest/Dai species, form, and Gigantamax mismatch branches. Shield uses the same vanilla instructions at each Sword site plus `0x30`.

| Validator family | Sword offset | Shield offset | Vanilla instruction | Meaning |
| --- | ---: | ---: | ---: | --- |
| Local species present | `main.text+0x00EA52AC` | `main.text+0x00EA52DC` | `0x1400001C` | Species present mismatch branch. |
| Local species missing | `main.text+0x00EA52C0` | `main.text+0x00EA52F0` | `0x540002E1` | Species missing mismatch branch. |
| Local form present | `main.text+0x00EA52F4` | `main.text+0x00EA5324` | `0x1400000A` | Form present mismatch branch. |
| Local form missing | `main.text+0x00EA5308` | `main.text+0x00EA5338` | `0x540000A1` | Form missing mismatch branch. |
| Local Gigantamax | `main.text+0x00EA5310` | `main.text+0x00EA5340` | `0x35000068` | Gigantamax mismatch branch. |
| Nest species present | `main.text+0x00EA76AC` | `main.text+0x00EA76DC` | `0x1400001C` | Species present mismatch branch. |
| Nest species missing | `main.text+0x00EA76C0` | `main.text+0x00EA76F0` | `0x540002E1` | Species missing mismatch branch. |
| Nest form present | `main.text+0x00EA76F4` | `main.text+0x00EA7724` | `0x1400000A` | Form present mismatch branch. |
| Nest form missing | `main.text+0x00EA7708` | `main.text+0x00EA7738` | `0x540000A1` | Form missing mismatch branch. |
| Nest Gigantamax | `main.text+0x00EA7710` | `main.text+0x00EA7740` | `0x35000068` | Gigantamax mismatch branch. |
| Dai species present | `main.text+0x00EA78B4` | `main.text+0x00EA78E4` | `0x1400001C` | Species present mismatch branch. |
| Dai species missing | `main.text+0x00EA78C8` | `main.text+0x00EA78F8` | `0x540002E1` | Species missing mismatch branch. |
| Dai form present | `main.text+0x00EA78FC` | `main.text+0x00EA792C` | `0x1400000A` | Form present mismatch branch. |
| Dai form missing | `main.text+0x00EA7910` | `main.text+0x00EA7940` | `0x540000A1` | Form missing mismatch branch. |
| Dai Gigantamax | `main.text+0x00EA7918` | `main.text+0x00EA7948` | `0x35000068` | Gigantamax mismatch branch. |

Build selection is by NSO build ID:

| Game | Build ID | Validator offset delta | Boss call site delta |
| --- | --- | ---: | ---: |
| Sword 1.3.2 | `A3B75BCD3311385AEED67FBEEB79CBB7BF02F471` | `0x00` | `0x00` |
| Shield 1.3.2 | `A16802625E7826BF83B6F9708E475B912A9AB7DF` | `0x30` | `0x90` |

NOPing only the branches is not enough. The summary mirror must also match the edited Adventure table.

Restore behavior:

- Restore copies the DA summary bytes back from the clean base executable.
- Restore replaces only owned validator NOPs with base instructions.
- Restore refuses unknown bytes at owned sites instead of guessing.
- Restore also removes owned boss target stubs if a future boss target patch is present and recognized.

## Code Pointers

The current implementation is intentionally split so each danger zone has one bouncer at the door.

| Code area | Source file | Role |
| --- | --- | --- |
| `SwShDynamaxAdventureArchive.WriteEdits` | `src/KM.Formats/SwSh/SwShDynamaxAdventureArchive.cs` | Writes row edits while preserving the existing FlatBuffer layout. |
| `SwShDynamaxAdventuresMainPatcher` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventuresMainPatcher.cs` | Writes the hardcoded summary mirror and Sword or Shield validator branch NOPs for identity edits. |
| `SwShDynamaxAdventureSafetyRules` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventureSafetyRules.cs` | Owns normal route replacement rules, special species filters, and move legality helpers. |
| `SwShDynamaxAdventureSeedPlanner` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventureSeedPlanner.cs` | Predicts rental and normal route rows from `KMaxLairRentalChoiceSeed`. |
| `SwShDynamaxAdventureSaveSeedService` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventureSaveSeedService.cs` | Reads and writes the save seed with checksum and backup verification. |
| `SwShDynamaxAdventuresBossTargetPatcher` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventuresBossTargetPatcher.cs` | Experimental Sword or Shield boss target remap primitive. Not proven safe in live testing yet. |
| `SwShDynamaxAdventuresEditSessionService` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventuresEditSessionService.cs` | Validates pending edits before they enter the review and apply flow. |
| `SwShDynamaxAdventuresWorkflowService` | `src/KM.SwSh/DynamaxAdventures/SwShDynamaxAdventuresWorkflowService.cs` | Loads rows, source state, vanilla snapshots, warnings, and change plans. |

## Runtime Map

This section is more technical on purpose. It is the part future DA work should read before deciding that one more branch patch will definitely fix everything. History has not been kind to that sentence.

### Generation

| Address | Role |
| --- | --- |
| `0x15DC8C0` | Random row picker. Shuffles row ordinals and filters by single capture, story gate, version, and duplicate guards. |
| `0x15DCED0` | Active route slot materializer. Allocates a fresh `0xB8` Pokemon wrapper for route slots. |
| `0x15DD330` | Complete row to wrapper rebuild. Applies species, form, level, ability, Gigantamax state, shiny behavior, IVs, moves, and other row fields. |
| `0x15D8F30` | Snapshots current selected command IDs and clears stale generated route slot IDs. It does not rebuild selected command objects. |
| `0x110E660` | Current selected ID snapshot helper used by the clearing path. |

### Generated Route Buffer

Generated route Pokemon wrappers use this slot formula:

```text
routeBuffer + route * 0x2850 + slot * 0x158 + 0x60
```

| Address | Role |
| --- | --- |
| `0x1405EA0` | Writes a generated route Pokemon wrapper. |
| `0x1405F50` | Reads a generated route Pokemon wrapper. |
| `0x14060C0` | Reads and validates a generated route wrapper. |
| `0x1407230` | Refreshes or marks a generated route slot. |
| `0x13AF910` | Broad generated route audit and reconciliation pass. |
| `0x134C6D0` | Reads generated route wrappers, inserts selected entries into a route manager, then refreshes route slots. |

Route indices are bounded to `< 0x20`; slot indices are bounded to `< 0x1E`.

### Selected Pokemon Projection

| Address | Role |
| --- | --- |
| `0x1026D90` | Selected object setter. Reads the generated route buffer, copies the generated route wrapper, updates selected metadata, and stores the selected wrapper at `event+0x3A0`. |
| `0x10B9FE0` | Projects the selected wrapper into `owner+0xB8`, inside the `0x160` SelectPokemon body. |
| `0x10BAD90` | Sends the `owner+0xB0` SelectPokemon body. This is too late to be the only repair point. |
| `0x1032240` and `0x1032540` | State 10 validators that consume selected route and session material. |

### Selected Command Bridge

| Address | Role |
| --- | --- |
| `0x10FFBE0` | Resolves selected IDs through the selected command manager. |
| `0x10FFEB0` | Installs selected command object families 1 through 5 for a selected ID. |
| `0x1124660` | Parses object 4's `0x10A` blob into selected manager route/hash records. |
| `0x1125440` | Object 4 parser. Requires multiple structured sections before publishing records. |
| `0x10250F0` | Launch object builder. Resolves selected IDs, copies owner route/hash material, and serializes object 2 into launch slots. |
| `0x11AEDC0` | SHA 256 and RSA style verifier used for signed selected command payload material. |

Object family notes:

- Object 1 carries Pokemon identity material.
- Object 2 is a raw `0x110` launch blob used by launch and battle state.
- Object 4 is a raw `0x10A` route/hash blob used to rebuild selected manager route/hash records.
- Object 5 is forwarded into session and matching setup.

### Owner Transport Projection

The DA owner/session projection path is:

```mermaid
flowchart TD
    A["0x10BAD90 sends owner+0xB0 SelectPokemon body"] --> B["0x10BAF30"]
    B --> C["0x10BCB80 transport send"]
    C --> D["0x10BC520 receive dispatcher"]
    D --> E["case 4: 0x10BBEC0 selected records at owner+0x470"]
    D --> F["case 5: 0x10BC010 selected IDs at owner+0x498"]
    D --> G["case 6: 0x10BC080 route selection payload at owner+0x4BC"]
    D --> H["case 7: 0x10BC120 route/hash pairs at owner+0x62C"]
    D --> I["case 8: 0x10BC260 seed/state bytes at owner+0x6B0"]
```

That is why direct late edits are risky. By launch, there are selected records, selected IDs, route selection payloads, route/hash pairs, and state bytes that all need to agree.

## Boss Findings

Boss rows are rows `226..272`.

Vanilla boss metadata:

| Property | Finding |
| --- | --- |
| Boss rows | `47`, all distinct species/forms. |
| Adventure indexes | `1001..1048`, with `1046` absent. |
| Capture flags | `IsSingleCapture` true on every boss row. |
| Single capture flag blocks | Unique, with unique low 32 bit save keys. |
| UI message ID | Every vanilla Sword boss row shares `0xCBF29CE484222645`. |
| Level | `70` on every boss row. |
| Ability roll | `0` on every boss row. |
| Gigantamax state | `1` on every boss row. |
| Ball | `4` on every boss row. |
| OT gender | `1` on every boss row. |
| Shiny roll | `1` on every boss row. |
| Guaranteed IVs | Five on every boss row. |
| Version buckets | `31` universal, `8` Sword, `8` Shield. |
| Story gated rows | `263..272`, including Necrozma and Ultra Beasts. |
| Nonzero boss form | Zygarde row `256`, species `718`, form `3`. |

Useful row examples:

| Row | Boss | Adventure index | Version bucket | Story gated |
| ---: | --- | ---: | ---: | --- |
| `228` | Articuno | `1003` | `0` | No |
| `229` | Mewtwo | `1004` | `0` | No |
| `244` | Palkia | `1019` | `2` | No |
| `263` | Necrozma | `1038` | `0` | Yes |

Static boss selection model:

```mermaid
flowchart LR
    A["Final boss target species"] --> B["0x15DCED0 final mode"]
    B --> C["Scan DA table by species"]
    C --> D["Matching boss row"]
    D --> E["0x15DD330 builds boss wrapper"]
```

Key static findings:

- `0x15DC8C0` is the random row picker for normal selection paths.
- `0x15DCED0` has a final mode target species path.
- In final mode, if the target species parameter is nonzero and the active slot type is `5`, it scans the DA table by species and materializes that row.
- `0x15DE4E0` scans DA table metadata by species and form only. It does not compare `AdventureIndex` in that helper.
- `0x15D615C` passes the target species through `w21` into `w1` before calling `0x15DCED0`.
- `0x15D68AC` passes the target species through `w20` into `w1` before calling `0x15DCED0`.

The first boss target candidate tried to remap Articuno species `144` to Mewtwo species `150` by branching those two call sites into appended stubs:

| Call site | Sword offset | Shield offset | Vanilla instruction | Source register | Stub idea |
| --- | ---: | ---: | ---: | --- | --- |
| Target species call A | `main.text+0x015D615C` | `main.text+0x015D61EC` | `0x2A1503E1` | `w21` | If target is Articuno, pass Mewtwo. Otherwise pass original target. |
| Target species call B | `main.text+0x015D68AC` | `main.text+0x015D693C` | `0x2A1403E1` | `w20` | If target is Articuno, pass Mewtwo. Otherwise pass original target. |

Stub allocation uses the current decompressed text end and stays inside the padded text area:

| Game | Stub A | Stub B | End after stubs | Padded text end |
| --- | ---: | ---: | ---: | ---: |
| Sword | `main.text+0x01900F30` | `main.text+0x01900F48` | `main.text+0x01900F60` | `main.text+0x01901000` |
| Shield | `main.text+0x01900FC0` | `main.text+0x01900FD8` | `main.text+0x01900FF0` | `main.text+0x01901000` |

Live result:

- The DA table stayed byte identical to vanilla.
- `.ro` and `.data` stayed byte identical to vanilla.
- The game froze during the save before DA.
- Therefore the current boss target branch and stub implementation is unsafe and is not exposed.
- The patcher can still recognize and restore owned Sword or Shield boss target stubs during cleanup.

Likely next boss research:

- Check again whether condition flags are live across the original `mov w1, w21` and `mov w1, w20` sites. The current stub uses `cmp`, which changes NZCV flags.
- Test a direct target species proof without branches only if it can be scoped safely.
- Rebuild the conditional remap as a stub that preserves flags if the call sites require flags.
- Only after target species remap is proven in live testing should row copy boss metadata be tested.

Product rule today:

- Boss identity edits stay blocked.
- Boss moves, ability, level, and IVs stay blocked.
- Cross version and story gate remaps stay blocked.
- Boss seed search is rejected because the rental choice seed does not choose final boss rows.

## Emulator And BCAT Notes

DA requests selected command material through the game's delivery/cache path. In emulator testing, this can matter because a BCAT sync can appear successful even when no real local delivery payload was populated.

Current understanding:

- The base DA roster is `underground_exploration_poke.bin`.
- `dai_encount` is an event/crystal raid archive, not the base DA roster.
- `normal_encount*`, `drop_rewards`, and `bonus_rewards` are normal raid distribution archives.
- No editable loose `gpoke` selected command payload has been identified as a normal RomFS table.
- Dense static files can look like payloads in a scanner. They should not be treated as selected command payloads unless a live runtime capture matches them.

This does not mean emulator BCAT behavior is the whole DA problem. It means BCAT behavior is one more thing to keep honest while testing selected command paths.

## Failure Modes And Lessons

| Failure mode | What it taught us |
| --- | --- |
| Save prompt, black screen, return to lobby | The row may parse, but later identity/session state rejected it. |
| Save prompt freeze | The patch can break the save before DA or route setup before the visible Adventure starts. |
| Game starts with no display | Broken executable output can affect unrelated runtime state. Restore the known good `main` before blaming DA data. |
| Magmar remained Magmar after a patch | The route seed did not select the edited row, or the patch hit the wrong surface. |
| Full table rebuild looked valid but failed | Parsing is not enough. Layout and omitted fields matter. |
| Boss row swap still resolved Articuno | Final boss path can scan by target species rather than row index. |

## Current Safety Rules

1. Normal route identity edits must stay in the conservative safe species class.
2. Species, form, and Gigantamax edits must stage the DA table and `exefs/main` together.
3. The hardcoded summary mirror must use `main.ro+0x00774054`.
4. Validator branch NOPs are a mirror aid, not a complete fix by themselves.
5. Move edits must be legal for the edited Pokemon unless preserving an exact vanilla exception.
6. Empty move slots are not valid for edited Pokemon.
7. Ability roll edits use `0..2` only when the selected row can store that value in place.
8. Level edits use `1..100`.
9. IV edits are normal row generation values.
10. Full table rebuilds are not safe source material.
11. Seed planning selects rentals and normal route encounters only.
12. Boss edits remain blocked until the target species and metadata paths pass live testing.
13. Restore flows should restore only DA owned table, summary, validator, or recognized boss target bytes.
14. Do not treat a successful save prompt as proof that the Adventure launch path is safe. The Max Lair has more exits than that.

## Validation Coverage

The current WIP coverage proves:

- Parsed in place edits preserve FlatBuffer omitted field layout.
- Record level rebuilds reintroduce omitted defaults.
- Scalar edits preserve base table length.
- Identity edits preserve table length and stage `exefs/main`.
- Shield identity mirror tests prove the build ID selects the shifted validator sites.
- Bad layered DA table lengths block edits that are not restores.
- Safe normal species options exclude duplicate, boss, special, absent, unable to Dynamax, non form 0, and out of range species.
- Normal route species/form validation allows Magmortar style replacements and rejects Necrozma style replacements.
- Move validation accepts compatible moves and blocks newly introduced incompatible moves.
- Ability option filtering hides values that would require adding an omitted FlatBuffer field.
- Vanilla DA move exceptions and Ditto zero slots are preserved only in their exact vanilla context.
- Seed prediction warns on boss rows and rows outside the loaded table.
- Save seed writing verifies checksums and backs up before replacement.
- Boss target patch tests verify static Sword and Shield branch and stub shape, but live testing currently marks that primitive unsafe.

## What Still Needs Research

| Research item | Why it matters |
| --- | --- |
| Boss target remap without save freeze | Needed before any final boss editor can ship. |
| Boss metadata copy or target species only design | Determines whether replacing a boss should patch the target species, copy row metadata, or both. |
| Version and story gate boss swaps | Cross bucket boss swaps may affect availability, capture flags, and progression. |
| Route and session fields | Ball, version, shiny, capture flag, story gate, and OT gender need separate proofs. |
| Runtime assist mode | Needed if future edits cannot be represented by table plus executable mirrors. |
| Selected command object rebuild | Required for anything that changes source payloads after verification. |

Until those are solved, DA stays focused on row based normal route edits plus seed planning. That is less flashy than an "edit literally everything" button, but it also produces fewer surprise trips back to the lobby. A trade worth making.
