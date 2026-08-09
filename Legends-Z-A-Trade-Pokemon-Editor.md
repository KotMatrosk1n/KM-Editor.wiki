# Legends Z-A Trade Pokemon Editor

Trade Pokemon Editor changes the Pokemon received from supported scripted trades. The request shown in the list identifies the event, but the received Pokemon payload is the writable owner.

## Typical Workflow

1. Open **Trade Pokemon** and select the trade by its request or received Pokemon.
2. Choose **Start Editing**.
3. Change the received Pokemon fields and save the local draft.
4. Review the Trade Pokemon pending fields in **Changes**.
5. Apply the reviewed output and reopen the workflow to confirm it.

## What You Can Edit

* received species and form;
* level and held item;
* ability mode, nature, gender, and shiny mode;
* four move slots;
* guaranteed perfect IV count and individual IVs.

Species choices come from Pokemon marked present in Z-A Pokemon Data. Requested Pokemon labels provide context; KM Editor does not invent or rewrite a direct request when the event stores that logic elsewhere.

Staging adds only the mapped received Pokemon payload to the normal Changes session.

The **Remove Trade Shiny Lock** action stages the displayed unlocked or default shiny mode for every currently locked supported trade. It does not modify the requested side of the event.

## Request Versus Received Data

```mermaid
flowchart LR
    A["Trade event"] --> B["Requested Pokemon or event condition"]
    A --> C["Received Pokemon payload"]
    B --> D["Display context only"]
    C --> E["Species, form, level, item, traits, moves, IVs"]
    E --> F["Reviewed Trade Pokemon change"]
```

For example, replacing the received species and moves changes what the player receives. It does not automatically change dialogue, the requested Pokemon, or a script-owned eligibility check. If the request is not exposed as a direct row, it remains read only rather than being inferred from the reward.

## Technical Safety

KM Editor stages only fields on the exact mapped received-Pokemon row. Species and form choices are reconciled against Z-A Pokemon Data, and invalid or unavailable identities block staging. Unrelated event data and unsupported Alpha fields remain preserved.

See also: [[Gift Pokemon Editor|Legends-Z-A-Gift-Pokemon-Editor]], [[Pokemon Editor|Legends-Z-A-Pokemon-Editor]], [[Changes and Apply]], and [[Z-A Troubleshooting|Legends-Z-A-Troubleshooting]].
