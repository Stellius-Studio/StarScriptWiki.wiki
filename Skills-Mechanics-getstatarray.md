## Description
Reads a MythicMobs custom item's own `mythicmobs:stats` NBT compound (the array-of-name/value
pairs a `Stats:` skill-config field produces on the item) into a single `name=value,name2=value2`
skill variable.

Note: this reads/writes the same `mythicmobs:stats` key MythicMobs/Crucible's own item-stat
editor uses for its `ADDITIVE`/`MULTIPLICATIVE`/`COMPOUND` stat-modifier system, so using this
alongside a Crucible item that also has real `Stats:` config on it will read/overwrite that data.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| var       |         | Skill-variable name to store the result in                                  | stats |
| slot      |         | Which item to read: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- getstatarray{var=itemstats} @trigger
- message{m="<gray><skill.var.itemstats>"} @self
```


## Aliases
None.
