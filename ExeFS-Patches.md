# ExeFS Patches

Executable patches are documented by feature. Each feature explains its supported game and build, owned output, validation, and restore behavior.

Use the page for the feature you actually want:

- [[Gameplay Settings]] for supported Sword and Shield, Scarlet and Violet, and Legends Z-A builds
- [[60FPS Patch]]
- [[Profanity Filter]]
- [[Catch Cap Editor]]
- [[IV Screen]]
- [[Hyper Training]]
- [[Shiny Rate]]
- [[Type Chart]]
- [[Royal Candy]]
- [[Fashion Unlock]]
- [[Gym Uniform Removal]]

The remaining feature pages in this list are Sword and Shield specific.

## How Feature Patches Work

Most of these tools synthesize one generated `exefs/main` from clean base bytes, existing recognized KM output, and the requested feature state. Each feature compares only its owned ranges. [[Gym Uniform Removal]] is the exception in this list: it writes a separate build-specific patch file.

```mermaid
flowchart LR
    A["Verified base executable"] --> C["Ownership-aware patch plan"]
    B["Recognized current output"] --> C
    D["Install, change, or uninstall one feature"] --> C
    C --> E["Generated executable output"]
    C --> F["Blocked if an owned range is foreign"]
```

For example, restoring Gameplay Settings to vanilla from an executable that also contains a compatible managed feature restores the Gameplay Settings ranges and leaves the other feature intact. Likewise, uninstalling IV Screen from an executable that also contains Catch Cap restores the IV Screen ranges and leaves the Catch Cap ranges intact. Replacing the whole generated executable outside KM Editor bypasses that guarantee.

Status words are about ownership, not only whether bytes differ from base. An installed state matches the feature's current known output, and a vanilla state matches base semantics. A foreign state contains bytes the feature will not claim. A blocked state means the tool cannot safely form a plan, which can also happen when the build is unsupported or required input is missing.

For shared ownership and conflict rules, see [[Hook Architecture]]. For a blocked or foreign executable state, use the troubleshooting page for the selected game.
