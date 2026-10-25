# Record Search And Inspector

Use record search to find a supported game record and Inspector to understand its current values, references, and source. These views help navigate an existing project. Editing remains in the record's owning editor.

## How To Use It

1. Validate the intended project in [Project Setup](Project-Setup).
2. Open record search from the command palette, or select an eligible record in an editor.
3. Search by readable name or stable identifier and open the exact supported result.
4. Read the available Inspector tabs, then make and stage any change in the owning editor.

Record lookup and Inspector remain available after the standalone Semantic Explore screen and the other Analysis Tools were removed in 2.6.8. Ordinary editor navigation does not automatically prepare those removed tools.

## Records, Layers, And Coverage

Supported root Items, Pokemon, and Moves records can provide semantic details when the selected game advertises coverage. Child records and unsupported domains do not gain a guessed data model. The visible tabs can include Compare, References, Impact, Provenance, and Notes, depending on that record's supported capabilities.

Base refers to the clean source, Layered includes supported Output Root overrides, and Pending includes only edits the provider can safely project. A partially covered pending field remains partial. Different game families retain their own field meanings and provider boundaries.

For example, a supported Pokemon record can reference a move in its learnset or another Pokemon as its evolution target. Those references identify known consumers; they do not establish every script, acquisition route, or battle consequence involving that Pokemon.

## Navigation And Freshness

Record tabs and stable target identities use the same guarded navigation as the editors. Selecting a result does not stage a change or discard an unsafe draft. A readable label can change without changing the record's identity.

Search and Inspector source observations run while those surfaces are open. Closing them stops further observations, and replies from an old project or superseded request are rejected. Late results cannot replace the current project's record context.

## Limits

Inspection does not write game output, replace Review, or grant permission to edit a protected field. Use [Mod Merger](Mod-Merger) for supported mod combination and [Changes and Apply](Changes-and-Apply) for reviewed editor writes. Notes and other [Workbench](Workbench) organization remain separate from mod output.
