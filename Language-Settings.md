# Language Settings

Language Settings change text owned by KM Editor. They do not translate, rewrite, or normalize the game data in your project.

That boundary is deliberate. A translated Save button is helpful. A silently translated item name inside an editable record is how mysteries begin.

## Included Interface Languages

| Language | Interface support |
| --- | --- |
| English | Included and used as the fallback |
| Spanish | Included |
| French | Included |
| German | Included |
| Russian | Included |
| Ukrainian | Included |
| Simplified Chinese | Included |

Choose a language in **Settings**. Interface labels update immediately. Loaded workflows that use game text are released and reload in the selected language as needed. Project output is not changed.

## What Changes

* Navigation, headings, buttons, status text, and tooltips owned by KM Editor.
* Project Setup and Settings labels.
* Changes, output plan, and diagnostics panel labels.
* Shared editor controls and field labels with shipped translations.
* Game Dump, Dump Importer, cache controls, and supported advanced editor controls.

## What Stays As Project Data

* File and archive paths.
* Record IDs, field keys, and other technical identifiers.
* Pending edit payloads.
* Exact paths, identifiers, and values inside diagnostics. Known diagnostic wording can still be translated.
* Names or text stored by a mod when no matching game language value exists.

```mermaid
flowchart LR
    A["Change app language"] --> B["KM Editor labels reload"]
    A --> C["Supported game name tables reload when needed"]
    B --> D["Project bytes stay unchanged"]
    C --> D
```

## Game Names And Messages

Supported Pokemon, trainer, move, and item workflows request matching game message tables when they reload. If the selected project contains that language, the editor uses those names for display. Where a matching table is unavailable, English game text can be used as the fallback.

This is lookup, not machine translation. Changing the app language does not create pending changes and does not rewrite a record.

## Mixed Language Screens

A screen can legitimately contain translated controls beside English or raw game values. Common reasons include:

* The selected game does not ship that message table.
* A value comes from a mod instead of a known game text table.
* A backend diagnostic includes exact technical details.
* A newly added interface phrase is using the English fallback.

If a normal KM Editor button or heading remains in the wrong language, report the screen and the selected language. If only an editable game value remains unchanged, that is usually expected.

## Related Pages

* [[Text Viewer]] is for inspecting actual game message data.
* [[Error Codes And Diagnostics]] explains why technical values remain raw in reports.
* Game-specific text behavior and source requirements are covered by [[Sword and Shield Overview|Sword-and-Shield-Overview]], [[Scarlet and Violet Overview|Scarlet-and-Violet-Overview]], and [[Legends Z-A Overview|Legends-Z-A-Overview]].
