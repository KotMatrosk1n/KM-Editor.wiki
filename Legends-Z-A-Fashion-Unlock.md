# Legends Z-A Fashion Unlock

Fashion Unlock makes supported clothing available in Outfit & Looks on Z-A 2.0.2, including at the first controllable point before choosing a starter. It also unlocks Canari-style pigtails, Jacinthe-style spiral curls, Ivor-style straight locks, Corbeau-style two-block cut, and Grisham-style slick back at the Hair Salon.

## Use The Editor

1. Validate matching Z-A Base RomFS and Base ExeFS with a writable Output Root.
2. Open **Advanced Editors > Fashion Unlock** and stage Install.
3. Open **Changes** from the sidebar, review the plan, and choose **Output as Standalone** or **Output for ZA Recomp**.
4. If your project already has the wardrobe-only output, use **Stage Reinstall** to add the hairstyles.
5. Use **Stage Uninstall**, then review and output through **Changes** to restore the owned clothing and salon conditions.

For example, install the output before starting a new save. Outfit & Looks can offer clothing without waiting for the initial story clothing gates. Native context and cutscene restrictions still apply.

## Data And Ownership

The feature edits four guarded clothing and early access instructions in the supported executable and the unlock conditions for the five hairstyles in both salon lineups. Standard salon purchases still apply. Standalone writes `exefs/main` and the salon data under `romfs`. ZA Recomp puts the salon data and executable patch in one mod folder. Enable **Code** when installing that output.

All owned sites must match the supported vanilla or complete installed state. A partial installation, changed source, conflicting owned instruction, or unsupported build blocks staging or review. Uninstall restores the owned executable instructions and salon conditions while preserving compatible unrelated edits. Outfits already saved remain in the save; removing the output does not revert those choices.

The [Fashion Catalog](Legends-Z-A-Fashion-Catalog) edits clothing records and is a separate tool. See [Changes and Apply](Changes-and-Apply) for review and output handling, and [ExeFS Patches](ExeFS-Patches) for shared ownership rules.
