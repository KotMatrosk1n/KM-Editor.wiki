# Flagwork And Save Viewers

These Sword and Shield viewers help inspect known flag definitions, derived save keys, save-block metadata, and source provenance. They are inspection and troubleshooting tools, not save editors.

## Before You Start

Choose the appropriate save file in Project Setup when you want its file metadata included, then validate the project. Work from a backup whenever a save file is involved.

## What They Show

- Known flag names, categories, kinds, value types, and defined defaults.
- Flag hashes and the derived low-32-bit save keys used to locate matching definitions.
- Known save-block key metadata and source provenance.
- Selected save-file metadata such as its name, size, fingerprint, and read status.

Use search to locate a known flag or block definition, then compare its key and metadata with the event, script, or editor you are investigating.

## Safety And Limits

These surfaces do not decode the selected save's current flag or block values. The save-file panel confirms which file was inspected, but it does not turn the definition browser into a live save-state viewer.

If a viewer is empty, confirm that **Validate Paths** succeeds and that the required project definitions are available. A different game version or output layer can also change what is available.

Related: [[Project Setup]], [[Error Codes And Diagnostics]], [[Sword and Shield Troubleshooting]]
