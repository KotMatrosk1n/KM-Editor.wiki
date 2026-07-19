# Wild Encounters Editor

The unprefixed Wild Encounters page covers Sword and Shield route, Wild Area, weather, surfing, flying, fishing, tree, Symbol, and Hidden encounter tables.

## Before You Start

Validate the correct game. Sword and Shield have separate vanilla availability maps, and a condition shown for one version may be absent in the other.

## How To Use It

1. Open **Encounters & Pokemon Sources > Wild Encounters**.
2. Select a location, then choose Symbol or Hidden and an available condition.
3. Select a slot and edit species, form, probability, or level range.
4. Stage the slot and review it in [[Changes and Apply]].

## Important Behavior

- Empty vanilla placeholder subtables are hidden instead of presented as real encounters.
- **Apply to All Conditions** copies the selected level changes to every available condition in the current encounter table.
- **Apply to Symbol** and **Apply to Hidden** copy compatible slot values only where a matching condition exists.
- **Clear Slot** writes species `0`, form `0`, and probability `0` for a Sword or Shield slot.

The edited probability table must still form a valid total. Clearing a weighted slot usually means redistributing its weight.

## Output And Safety

Multi-slot copy operations use atomic staging. KM Editor validates level pairs, probability totals, and empty weighted slots before output.

## Common Problems Or Limits

- **A weather or fishing tab is absent:** that condition is empty or unavailable in the selected game's vanilla table.
- **Copy skipped a condition:** no compatible destination table exists.
- **Validation rejects the table:** check the probability total and min/max levels.
- **The wrong encounters appear:** validate paths after changing Output Root.

Related: [[Pokemon Editor]], [[Static Encounters Editor]], [[Changes and Apply]], [[Sword and Shield Troubleshooting]]
