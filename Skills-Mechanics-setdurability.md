## Description
Sets an item's REMAINING durability to an absolute value (Skript's own "durability" concept — the
inverse of raw accumulated damage). Clamped to `[0, max durability]`; a value of `0` leaves the
item at 1 durability short of breaking rather than destroying it.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| amount    |         | The remaining durability to set, resolved fresh per cast                    | none (required) |
| slot      |         | Which item to modify: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- setdurability{amount=50} @trigger
```


## Aliases
None.
