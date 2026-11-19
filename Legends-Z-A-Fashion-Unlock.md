# Legends Z-A Fashion Unlock

Fashion Unlock makes supported clothing available in Outfit & Looks on Z-A 2.0.2 while its output is active, including at the first controllable point before choosing a starter.

## Use The Editor

1. Validate matching Z-A Base RomFS and Base ExeFS with a writable Output Root.
2. Open **Advanced Editors > Fashion Unlock** and stage Install.
3. Review the executable changes in **Changes** and Apply.
4. Use **Stage Uninstall**, Review, and Apply to restore the owned instructions.

For example, install the output before starting a new save. Outfit & Looks can offer clothing without waiting for the initial story clothing gates. Native context and cutscene restrictions still apply. Hair, makeup, and salon progression keep their existing rules.

## Data And Ownership

The feature owns four guarded instructions, 16 bytes total, in the supported executable. These cover clothing availability and opening story access. Shared purchase and reward checks remain unchanged. It writes standalone LayeredFS `exefs/main` through the same staged workflow as Sword and Shield Fashion Unlock; it does not write a save or grant inventory ownership.

All owned sites must match the supported vanilla or complete installed state. A partial installation, changed source, conflicting owned instruction, or unsupported build blocks staging or review. Uninstall restores the original 16 bytes and preserves compatible unrelated executable edits. Outfits already saved remain in the save; removing the output does not revert those choices.

The [Fashion Catalog](Legends-Z-A-Fashion-Catalog) edits clothing records and is a separate tool. See [Changes and Apply](Changes-and-Apply) for review and output handling, and [ExeFS Patches](ExeFS-Patches) for shared ownership rules.
