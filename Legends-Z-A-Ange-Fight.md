# Legends Z-A Ange Fight

Ange Fight is an advanced editor for the direct fight values used by the Ange encounter. It changes the HP of both Eternal Flowers and the separate Pokemon and player damage values for ten mapped attacks.

Ember uses the normal move system and is intentionally not part of this editor.

## Before You Start

* Select Pokemon Legends Z-A and validate the project.
* Configure the Support Folder and a writable Output Root.
* Finish or discard other pending changes. Ange Fight uses its own edit session.

## What You Can Edit

* Blue Flower HP.
* Red Flower HP.
* Damage to Pokemon for each mapped attack.
* Damage to the player for each mapped attack.

Flower HP must be at least 1. Damage can be 0 or higher. The two damage targets are independent, so changing one does not change the other.

## How To Use It

1. Open **Advanced Editors > Ange Fight**.
2. Review the current status and source layers.
3. Change the flower HP or attack damage values.
4. Choose **Stage Ange Fight**, then **Review**.
5. Inspect every target in the plan and choose **Apply**.

**Reset to Vanilla** returns the current draft to the verified vanilla values. Stage the reset and apply it to write that result.

**Stage Uninstall** is available when Ange Fight-owned output is detected. It restores the owned values from the verified vanilla sources.

## Output And Safety

Ange Fight prepares its data members and the Standalone descriptor as one reviewed batch. It verifies the source set again before applying, preserves unrelated member data, and rolls back the batch if promotion fails.

Uninstall removes a generated member only when its complete result matches the base member. A member that still contains unrelated changes is retained with only the Ange Fight-owned values restored.

## Common Problems Or Limits

* **The editor is unavailable:** confirm the Support Folder, base paths, and Output Root, then validate again.
* **Staging is blocked by pending work:** finish or discard the other edit session first.
* **An attack is missing:** only the ten verified direct-damage attacks are exposed.
* **You need to edit Ember:** use the normal Moves Editor.

Related: [[Moves Editor|Legends-Z-A-Moves-Editor]], [[Changes and Apply]], [[Z-A Overview|Legends-Z-A-Overview]], [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]]
