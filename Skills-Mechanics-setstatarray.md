## Description
The write counterpart of `getstatarray`: overwrites an item's `mythicmobs:stats` NBT compound
from a flat `name=value,name2=value2` string. This is a full replace, not a merge — existing
entries not present in the new string are dropped.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| stats     |         | The stats to write, as `name=value,name2=value2`, resolved fresh per cast    | none (required) |
| slot      |         | Which item to modify: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- setstatarray{stats=damage=5.0,mass=12.4} @trigger
```


## Aliases
None.
