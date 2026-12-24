# Legends Z-A Game Dump

Game Dump exports supported Z-A project data as readable files for reference, comparison, or spreadsheet work. It is read only: it does not change the source project or Output Root.

## Quick Export

1. Validate the Z-A project whose effective data you want to inspect.
2. Open **Game Dump** and choose one or more categories.
3. For Text, keep the default **All languages** choice or choose one explicit game-text language.
4. Use the default editable YAML format or choose an available technical format, then select an empty or dedicated destination.
5. Read the generated manifest before treating the export as complete.

For example, export Items as TSV plus JSON when you want a spreadsheet-friendly table and a structured copy of the same supported records. The Items output can then be used as a reference while preparing a price file for [[Dump Importer|Legends-Z-A-Dump-Importer]].

## Editable Records

[Editable YAML Game Dumps](Editable-YAML-Game-Dumps) separates editable `values` from reference fields. Text parts retain their exported language identity and exact controls. Large categories split into numbered files near 4 MiB boundaries without splitting a record. Import each changed file separately; files above 64 MiB are rejected.

For example, change a supported level in a trainer's exported party `values`, keep the party entry's ID and source fingerprint, then preview the YAML and inspect the trainer pending edit. A stale source or one invalid field prevents that whole file from replacing its prior imported batch.

## Categories

* Pokemon
* Trainers
* Wild Encounters
* Scripted Bosses
* Gift Pokemon
* Trade Pokemon
* Moves
* Text
* Items
* Placement
* Shops
* Behavior
* Type Chart

Every available category offers editable YAML. Table categories also support their existing TSV, CSV, JSON or combined formats, and Text retains TXT and JSON exports. Each selected category receives its own folder, and the dump includes a manifest describing the files and any diagnostics.

**Scripted Bosses** exports 31 profiles with 27 primary controllers and four supporter profiles. Kakuna, Beedrill, and the two Binacle groups each have three attacks. The complete catalog contains 152 actions and 328 action-phase cells. The primary-boss scope remains 140 actions and 316 cells. Each nested profile describes Battle Stages, HP Phases, controller actions, selectors, Normal/Plus/Boss runtime variants, availability, and editability. JSON is the clearest format when you need to retain that nested relationship; tabular formats are useful for sorting projected rows.

## Text Languages And Coverage

Z-A Text export is independent from KM Editor's interface language. It defaults to all 11 supported game-text languages, or you can choose exactly one: English, Spanish, French, German, Italian, Japanese Kana, Japanese Kanji, Korean, Latin American Spanish, Simplified Chinese, or Traditional Chinese.

For the technical JSON and TXT formats, all selected languages are combined into `Text/text.json`, `Text/text.txt`, or both. Every output row carries its language. TXT rows use `Language`, `Label`, and `Value` columns separated by tabs; JSON keeps the structured language, message key, source path, line index, and value fields.

The verified clean inventory contains 427 DAT/TBL message pairs and 76,810 editable DAT lines in each language, or 844,910 editable lines across all 11. Game Dump uses the complete unpaged Text source inventory, not only the 500-row page currently visible in Text Viewer. A project missing a requested language can resolve English fallback data with a warning; the manifest records requested language, resolved language, whether fallback was used, a fallback reason when available, source-file count, and row count so the substitution remains explicit.

Use Game Dump to take a readable snapshot, compare data or edit supported YAML values for [Dump Importer](Legends-Z-A-Dump-Importer). An unavailable category remains blocked with a diagnostic instead of producing a result that looks complete.

CSV, TSV, and TXT exports include a UTF-8 byte order mark for compatible spreadsheet and text programs. This preserves readable translated names without changing record identity or the editable YAML contract.

## How A Dump Is Built

```mermaid
flowchart LR
    A["Validated Z-A project"] --> B["Selected categories and Text languages"]
    B --> C["Build every output in staging"]
    C --> D["Write manifest schema 2"]
    D --> E{"Complete run succeeds?"}
    E -->|Yes| F["Promote category files"]
    F --> G["Promote manifest last"]
    E -->|No| H["Keep previous destination snapshot"]
    F -->|Promotion fails| I["Roll back touched files"]
```

Game Dump uses the same supported workflow view that the editor can resolve for the selected project. It does not copy every internal file or claim that an unsupported category was exported. `manifest.json` uses manifest schema `2`, and each category entry uses category schema `1`. The manifest is the technical index for that generation: it records category formats, row counts, files, metadata, and diagnostics.

Generation is transactional across the complete selected run. A failure discards staging or attempts to restore every touched target, and the manifest is promoted last. If Windows blocks complete restoration, KM Editor reports the failure and retains recovery copies. Every selected category overwrites its exact fixed output path, regardless of whether the prior manifest is trusted. For a successful KM Editor schema-2 manifest with category schema `1`, an exact format-to-file match, safe paths, and the same game, selected categories replace their previous entries and obsolete owned format files are removed, while only complete unselected categories are carried forward. A trusted prior snapshot for another game is replaced as a whole, including prior owned categories not selected in the Z-A run. Files outside the selected output paths and trusted stale-cleanup scope are preserved; legacy, incomplete, malformed, non-KM, unsafe-path, or otherwise untrusted manifests do not authorize deletion of the stale files they claim.

## Read-Only Boundary

Export destinations are separate from the Output Root. A dump is reference data, not a loadable mod and not a reviewed change plan. Editing a generated file does nothing to the project until Dump Importer accepts and stages it for Changes. YAML preserves game, category, language, document and record identities and source fingerprints; technical price imports retain their separate supported columns.

See also: [[Z-A Overview|Legends-Z-A-Overview]], [[Dump Importer|Legends-Z-A-Dump-Importer]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
