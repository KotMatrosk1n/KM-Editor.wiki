# Legends Arceus Trainers And Event Records

PLA has separate Trainers, Gift Pokemon, and Static Encounters editors. They expose supported fields in existing parties and events while preserving scripted roles, party sizes, and protected species.

## How To Use It

Open the relevant editor after [Project Setup](Legends-Arceus-Overview#project-setup), select an existing record, and Start Editing. Change the available party fields, Stage the complete group, then Review and Apply.

Supported fields include level, effort levels, move choices, and move mastery. Trainer records can also expose gender and species/form choices where the role permits replacement. Level is 1 through 100; effort levels are 0 through 10. These are PLA effort levels, not numeric EVs.

## Trainers

Existing parties come from supported `bin/trainer/trdata_*.bin` resources. The editor retains party membership and slot order rather than adding arbitrary battle participants.

Trainer names, classes, and Pokemon form names resolve from their game text references and follow the selected game text language plus staged or applied Text edits. A search match keeps the complete trainer party together. An unresolved name retains its original ID with an explicit fallback, and protected Pokemon selectors show their names without enabling replacement.

Ordinary trainer roles can permit species and form changes. Supported fixed battle roles retain their identity. Special bosses, protected species, and unqualified scripts stay protected even when their records can be inspected.

For example, changing a supported opponent's level and mastered move flags updates that existing slot. It does not change its battle introduction, trainer script, participant count, or event progression.

## Gift Pokemon

Gift records come from `bin/pokemon/data/poke_add.bin`. Only the supported gift record exposes its permitted level, effort, and move fields. Its species and form stay fixed; the editor does not provide a complete replacement of the starter selection or its surrounding scenes.

Protected gift events remain visible without becoming editable. Do not infer that a general Pokemon selector elsewhere makes those events safe to replace.

## Static Encounters

Static records come from `bin/pokemon/data/poke_event_encount.bin`. Supported ordinary and quest encounter slots retain their species/form identity and scripted conditions while allowing the available battle fields to change.

Legendary encounters, special boss forms, and unsupported roles stay protected. Existing party size and ordering are retained. This editor does not author new placements or redirect story events.

## Output And Safety

Changes to several party members are validated together. The writer preserves hidden fields, event identities, and unrelated records, and combines supported changes through PLA's shared Review and Apply transaction.

Typed row clipboard actions accept only compatible record kinds and revalidate the destination's restrictions. A valid source row does not override a protected destination. Source changes after Review require a new plan.

Related: [Wild Encounters](Legends-Arceus-Wild-Encounters) and [Pokemon Data](Legends-Arceus-Pokemon-Editor).
