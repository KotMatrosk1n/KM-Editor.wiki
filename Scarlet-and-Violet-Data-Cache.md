# Scarlet And Violet Data Cache

The Scarlet and Violet cache keeps reusable information from the Base RomFS archive so editors can reopen data without repeating every archive lookup. It is separate from the caches used by other game families.

## Cache Modes

| Mode | Persistent contents | Good choice when |
| --- | --- | --- |
| Minimal | No persistent archive cache | Disk use matters more than repeated loading |
| Balanced | Archive index and warmup metadata | You want the recommended mix of speed and size |
| Performance | Balanced data plus known decompressed payloads | You repeatedly open many Scarlet and Violet editors |

The cache size limit can be set to `128 MB`, `256 MB`, `512 MB`, `1 GB`, or `2 GB`. The limit is a ceiling, not a target. Older reusable payloads are evicted as needed, and an entry that does not fit is loaded on demand instead of making the cache grow without bounds.

## What The Cache Owns

Persistent cache entries come from the Base RomFS archive. They may include:

* The archive index used to locate virtual files.
* Warmup progress and small status manifests.
* Known decompressed payloads in Performance mode.

The cache does not own:

* Pending changes.
* Files in the Output Root.
* Applied output.
* Advanced executable edits.

Output Root is intentionally not part of the persistent cache key. Existing loose output is checked when an editor reads a virtual path, so a newly applied or replaced layered file is not hidden behind an old cached copy.

## Warmup And Responsiveness

Warmup prepares commonly used Scarlet and Violet paths in small batches. Foreground editor work has priority, and warmup yields between batches rather than holding the app until every path is ready. Completed entries are skipped on later passes.

Balanced mode warms the archive index and metadata. Performance mode may also retain decoded payload bytes. That is why Performance normally uses more disk space while reducing repeated decoding work.

## Refresh And Cleanup

Opening or validating a project, applying output, and refreshing editor data clear stale in memory editor snapshots. Reusable base archive indexes remain available when their source identity still matches.

Use **Clear Cache** when:

* The Base RomFS archive was replaced in place.
* Cache diagnostics report an invalid or unreadable entry.
* An editor still shows stale base data after paths were validated and the correct layer was confirmed.
* You want to reclaim the configured cache storage.

Clearing the cache does not remove pending edits or output files. The next editor open may take longer while required data is rebuilt.

Changing cache mode or its size limit can remove entries that no longer belong in the selected policy. Cache status is read from small metadata files, so viewing the cache page does not load the full working set.

## If Data Still Looks Stale

First confirm the selected game, Base RomFS, and Output Root, then run **Validate Paths**. Remember that a supported loose file in Output Root takes precedence over base archive data. If the source archive itself changed and the displayed base data is still old, clear the cache and reopen the editor.

See [[Scarlet And Violet Troubleshooting|Scarlet-and-Violet-Troubleshooting]] for a complete recovery sequence.
