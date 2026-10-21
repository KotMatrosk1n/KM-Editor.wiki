# Game Dump

Game Dump exports supported editor data to a separate folder for review, comparison, scripting, or spreadsheet work. This shared page covers Sword and Shield plus Scarlet and Violet. Legends Z-A uses [[Legends Z-A Game Dump]].

## Before You Start

Validate the project and choose a dedicated destination folder that does not overlap Base RomFS, Base ExeFS, or Output Root. A dedicated folder makes the generated manifest an unambiguous inventory. Every selected category overwrites its exact fixed output path even when the previous manifest is not trusted; files outside those selected paths and the trusted stale-cleanup scope are preserved.

## How To Use It

1. Open **Tools > Game Dump**.
2. Choose a destination folder. KM Editor remembers it separately for each game.
3. Search or filter the available categories, then select the categories and formats you need.
4. Inspect the selections above and confirm the selected category count in the numbered **Review** section.
5. Choose **Generate Dump Files**.

YAML is the default editable format for every available category. Export, change supported `values` fields, then preview the file in Dump Importer to stage it through the owning editor. [Editable YAML Game Dumps](Editable-YAML-Game-Dumps) explains record identities, source fingerprints, exact error locations and reimport ownership. TSV, CSV, JSON and TXT remain available where supported for technical review.

## How Export Resolution Works

Game Dump uses the same effective project sources as the editors. A supported loose file in Output Root takes precedence over its clean base source, so the export describes the project you validated rather than an unrelated base-only snapshot.

```mermaid
flowchart LR
    A["Validated effective project"] --> B["Selected categories and options"]
    B --> C["Build complete staging snapshot"]
    C --> D["Write manifest schema 2"]
    D --> E{"Every selected output succeeded?"}
    E -->|Yes| F["Promote category files"]
    F --> G["Promote manifest last"]
    E -->|No| H["Discard staging and keep previous snapshot"]
    F -->|Promotion fails| I["Restore touched files or retain recovery copies"]
```

Export is a projection, not a byte-for-byte backup. A TSV row can make a mapped field easy to compare while omitting internal structure that KM Editor preserves when editing the original format. Keep the original clean sources and Output Root even when you also keep a readable dump.

## Game Differences

Both shared workflows can export items, Pokemon, moves, text, trainers, gifts, trades, wild and static encounters, shops, placement, and the type chart when their sources are available. Sword and Shield also has rental, raid battle, raid reward, raid bonus reward, behavior and Held Item Chance categories. Scarlet and Violet has a Tera Raid category instead.

## Technical Text And Rental Exports

CSV, TSV, and TXT exports include a UTF-8 byte order mark so compatible spreadsheet and text programs recognize non ASCII names correctly. For example, accented names and translated item labels should remain readable when opening a CSV directly. This changes encoding identification, not record IDs or YAML ownership.

Sword and Shield rental exports include all move slots and resolved move names. Empty slots remain empty rather than borrowing another slot's label. These readable columns do not create new editable YAML fields.

## Output

Each category writes to its own folder. `manifest.json` uses manifest schema `2`; every category entry currently uses category schema `1`. The manifest records the producer, optional producer version, generation time, game family, selected game, success state, categories, generated relative paths, file sizes, metadata, and diagnostics. The desktop supplies its installed app version as the producer version; older integrations can leave that field empty. A category entry records its ID, format, schema version, row count, and category metadata. Categories that cannot load remain unavailable with a reason instead of producing empty output.

A two-category export can look like this:

```text
dump folder/
  items/
    items.tsv
  pokemon/
    pokemon.json
  manifest.json
```

The exact filenames and available formats remain category-specific. Use the manifest as the authoritative inventory instead of assuming every selected category produces the same pair of files.

## Atomic Generation And Manifest Ownership

Game Dump builds every selected category and `manifest.json` in a staging area. It promotes category files first and the manifest last only after the complete run succeeds. A category, manifest, or promotion failure attempts to restore every touched target. If Windows blocks a restore, KM Editor reports the failed run and retains the transaction's recovery copies instead of deleting them.

When the destination has a trusted KM Editor schema-2 manifest for the same game, a selected category replaces its previous manifest entry and generated files. Obsolete owned format siblings are removed; for example, changing Items from TSV plus JSON to JSON removes the old Items TSV. An unselected category is carried forward only when every file required by its declared format still exists. Ownership is trusted only from a successful KM Editor manifest with the supported manifest and category schema versions, an exact format-to-file match, and safe relative file paths. Legacy, unversioned, incomplete, malformed, non-KM, or unsafe-path manifests are not deletion authority, so the stale files they claim are preserved unless a path is also the exact current output target of a selected category.

Generating a different game into that destination replaces the trusted prior dump snapshot as a whole, including prior owned categories that are not selected in the new run. A dedicated per-game destination avoids mixing dump generations with unrelated files.

Game Dump never stages game edits and never writes to the project's Output Root. Use [[Dump Importer]] or a normal editor when you want to turn supported external data back into staged changes.

### Worked Example

Suppose you select Items as TSV and Pokemon as JSON. The result contains separate category output plus one manifest describing both requests. The Items table is convenient for sorting prices in a spreadsheet. The Pokemon JSON retains nested exported structure where that category supports it. Generating those files does not create an Items or Pokemon pending session.

If you later change an item price in the Output Root, validate that project and export Items again to capture the effective changed value. A stale earlier export remains an earlier observation; it does not update itself when the project changes.

## Common Problems Or Limits

- **A category is unavailable:** the selected game, project files, or workflow does not support it.
- **An unrelated file remains in the destination:** only trusted manifest-owned dump files are managed. Use a dedicated destination when the folder should contain nothing except the current dump.
- **An existing file at a selected category path was replaced:** that exact path is the requested output target even when an older manifest is absent or untrusted. Restore your own copy if needed, then use a dedicated destination for the next generation.
- **The previous dump remains after a failure:** this is intentional atomic behavior. Fix the reported category or destination problem and generate again.
- **The dump differs from the editor:** run **Validate Paths** after changing Output Root, then export again.
- **An exported column cannot be imported:** YAML edits only registered `values` fields; reference fields and unsupported structural changes remain outside the importer.

Related: [[Dump Importer]], [[Legends Z-A Game Dump]], [[Project Setup]], [[Sword and Shield Troubleshooting]], [[Scarlet and Violet Troubleshooting]]
