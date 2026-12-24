# Legends Z-A Ange Fight

Ange Fight is an advanced editor for the direct fight values used by the Ange encounter. It changes the HP of both Eternal Flowers and the separate Pokemon and player damage values for ten mapped attacks.

Ember uses the normal move system and is intentionally not part of this editor.

To replace the pokemon shown before the fight, use [Endgame Scenes](Legends-Z-A-Endgame-Scenes).

## Quick Workflow

1. Open **Advanced Editors > Ange Fight**.
2. Review the detected source state and choose **Start Editing**.
3. Change flower HP or one or more direct-damage values.
4. Choose **Stage Ange Fight** and open **Changes** from the sidebar.
5. Choose **Review**, check the planned targets, then choose **Output as Standalone** or **Output for ZA Recomp**.

## Before You Start

* Select Pokemon Legends Z-A and validate the project.
* Configure the Support Folder and a writable Output Root.

## What You Can Edit

* Blue Flower HP.
* Red Flower HP.
* Damage to Pokemon for each mapped attack.
* Damage to the player for each mapped attack.

Flower HP must be at least 1. Damage can be 0 or higher. The two damage targets are independent, so changing one does not change the other.

**Reset to Vanilla** returns the current draft to the verified vanilla values. Stage the reset and apply it to write that result.

**Stage Uninstall** is available when Ange Fight-owned output is detected. It restores the owned values from the verified vanilla sources.

## Output And Safety

Ange Fight prepares its data members as one reviewed batch. Standalone also writes the descriptor. ZA Recomp places the data in the `za-recomp` mod folder. It verifies the source set again before applying, preserves unrelated member data, and rolls back the batch if promotion fails.

Uninstall removes a generated member only when its complete result matches the base member. A member that still contains unrelated changes is retained with only the Ange Fight-owned values restored.

```mermaid
flowchart LR
    A["Blue and Red Flower HP"] --> C["Ange Fight reviewed plan"]
    B["Ten Pokemon and player damage pairs"] --> C
    C --> D["Owned data members"]
    C --> E["Descriptor for Standalone"]
    D --> F{"Batch promotion succeeds?"}
    E --> F
    F -->|Yes| G["Keep the complete result"]
    F -->|No| H["Roll back the batch"]
```

## Technical Mapping

Each exposed direct attack has two independent damage targets. Changing Damage to Pokemon does not derive or overwrite Damage to Player, and the reverse is also true.

| Bullet ID | Attack ID |
| ---: | ---: |
| `2004` | `2146` |
| `2005` | `2147` |
| `2006` | `2148` |
| `2007` | `2149` |
| `2008` | `2150` |
| `2011` | `2153` |
| `2012` | `2154` |
| `2013` | `2155` |
| `2014` | `2156` |
| `2015` | `2157` |

For example, raising the player damage on the row backed by Attack ID `2146` leaves that row's Pokemon damage unchanged. It also leaves the other nine Attack IDs unchanged. Ember follows a different runtime move path, so it remains in [[Moves Editor|Legends-Z-A-Moves-Editor]].

## Common Problems Or Limits

* **The editor is unavailable:** confirm the Support Folder, base paths, and Output Root, then validate again.
* **Staging is blocked by pending work:** finish or discard the other edit session first.
* **An attack is missing:** only the ten verified direct-damage attacks are exposed.
* **You need to edit Ember:** use the normal Moves Editor.

Related: [[Moves Editor|Legends-Z-A-Moves-Editor]], [[Changes and Apply]], [[Z-A Overview|Legends-Z-A-Overview]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
