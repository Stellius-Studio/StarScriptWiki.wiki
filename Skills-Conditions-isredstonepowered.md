## Description
True if the target block's redstone power level matches `power=` (default `>0`, so the
un-configured case reads as "is it powered at all" — the same as before this condition supported
a range).

Uses the block's real power level (0-15), not the older "directly or indirectly powered"
boolean check — for a block that's only *indirectly* (quasi-)powered, its own power level can
still read 0 even though it's considered "powered." `power=>0`'s behavior is very close to but
not byte-for-byte identical to the old check for that specific edge case.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| power | p | Power level range to match (e.g. `>0`, `<=5`, `13`) | `>0` |


## Examples
```yaml
Skills:
- message{m="block is powered"} @trigger ?isredstonepowered

# Nearly-full-power response.
- message{m="strong signal"} @trigger ?redstonepower{p=>13}
```


## Aliases
`redstonepower`


## See Also
- [lightlevel](Skills-Targeters-lightlevel) — the targeter-side equivalent of range-based world-state filtering.
