# Spreadsheet Import

Spreadsheet Import loads CSV and TSV import profiles and previews backend edit session changes before applying them. It is for bulk edits that deserve structure instead of 400 manual clicks and quiet despair.

## What It Shows

- Available import profiles.
- Profile metadata and expected input format.
- Preview diagnostics.
- Records and fields that would be changed by the import.

## What It Can Do

- Parse CSV or TSV input for supported profiles.
- Preview changes before staging them.
- Route imported edits through the same edit session and apply workflow as manual editor edits.

## Good For

- Bulk editing supported data from spreadsheets.
- Reviewing large edit sets before applying.
- Reusing structured data prepared outside KM Editor.

## Notes

Spreadsheet Import intentionally starts with preview. Imported data should be validated and reviewed through [[Changes and Apply]] before writing output.
