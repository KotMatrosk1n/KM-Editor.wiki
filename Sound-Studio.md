# Sound Studio

Sound Studio browses and plays discovered game recordings without changing game data. It appears under **Tools**, below 3D Model Editor, for Sword, Shield, Scarlet, Violet, Legends Z-A, and Legends Arceus.

## How To Use It

1. Validate the selected game in [[Project Setup]].
2. Open **Tools > Sound Studio** and choose a category or enter a search.
3. Select a recording to prepare it. Selection does not start playback.
4. Use Play, Pause, Stop, the seek control, volume, and mute to audition it. Enable repeat or an available embedded loop when needed.

Categories include music, cries, battle effects, interface sounds, ambience, and other discovered content. Names are shown where a reliable mapping exists. Bank names and media identifiers remain available when no readable name is known.

## Recordings, Banks, And Events

The catalog distinguishes a recording from an event that references one or more recordings. Sound packages and banks can contain media directly or refer to media elsewhere in the selected game's source graph.

```mermaid
flowchart LR
    A["Game audio packages and banks"] --> B["Catalog records and references"]
    B --> C{"Playable recording?"}
    C -->|"Yes"| D["Decode selected media"]
    D --> E["Player, volume, and meters"]
    C -->|"No"| F["Original identifier and explanation"]
```

For example, a battle event may reference several sound effects. Playing one of its recordings auditions that sample; it does not recreate the event's timing, random selection, layers, spatial effects, or other game logic. Procedural audio may have no standalone recording to play.

Unsupported formats, missing references, and unresolved events stay discoverable with an explanation. A category describes the available evidence, not a promise that every item is a complete song or a playable event.

## Playback And Analysis

The player supports seeking, repeat, embedded sample loops, and remembered volume and mute. Peak and RMS meters measure the current audio after app volume. Clipping indication and peak hold help identify loud recordings. The optional spectrum follows the playing audio and respects reduced motion preferences.

Stop returns playback to its initial position. Navigation or a project change stops playback and releases the active player resources. Only the selected recording is decoded, with bounded scheduled audio instead of decoding the entire catalog. Individual recordings above 64 MiB are rejected. Multichannel recordings use a stereo auditioning mix.

Supported music track references resolve to complete recordings under Music / BGM. Shared recordings inherit a category when their bank uses agree. Ambiguous uses remain under Other, and original identifiers remain available. Playback still auditions individual recordings rather than reconstructing interactive events.

## Source Checks And Limits

Catalog identities belong to the selected project and source state. Loading checks that the recording still belongs to that catalog and that its source has not changed. After changing source files or project paths, reload the catalog before selecting the recording again.

The bundled decoder supports the observed Vorbis, PTADPCM, Opus, PCM, and ADPCM formats. This does not guarantee playback for every future bank version or codec layout. No game audio is bundled with KM Editor.

Sound Studio is read only. It does not replace, export, or edit audio, write output, or reconstruct complete interactive events. Decoder licenses are available from the player details and in the application assets.

## Legends Arceus

PLA reads banks and packages from `bin/sound/NX64/wwise/bank/`, with supported output taking precedence over Base. It supports the observed bank version 135 and can resolve a missing or prefetched recording to complete media in the same audio directory when the match is unique. Ambiguous matches stay unresolved rather than selecting an arbitrary recording.

Browsing does not require compression support and writes no game data. Playback auditions an individual recording, not its event graph, interactive music sequencing, or spatial effects. Both the recording container and referring bank participate in source checks, including same size replacements. Reload after a source change.

PLA audio replacement and event editing are unavailable. A discovered event ID is not a playable event simulation.

## Restored Pokemon Cries

[Restore Missing Pokemon](Restore-Missing-Pokemon) adds supported cry resources to the effective Sword and Shield sound banks. Sound Studio browses the resulting recordings through its normal bank inventory. Audio ownership stays with the restoration; removing assets must preserve recordings belonging to other Pokemon.

Copied output can also receive restored Pokemon names and cry filtering without restoration ownership metadata. Recognition requires all 13 playable samples for a supported species and form plus its matching playback event in `romfs/bin/sound/NX64/wwise/bank/Common.bnk`. Existing restoration metadata takes precedence.

For example, a complete copied Piplup cry set can appear under Piplup in the Cries category. Missing samples, a missing event, or matching IDs in an unrelated bank do not establish that identity. This is discovery only: Sound Studio does not change audio bytes, adopt the restoration, or gain permission to remove its files.

Related: [[3D Model Editor]], [[Project Setup]], and [[Error Codes And Diagnostics]].
