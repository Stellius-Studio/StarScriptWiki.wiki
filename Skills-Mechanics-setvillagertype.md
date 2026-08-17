## Description
Sets a villager's biome type (`desert`, `jungle`, `plains`, `savanna`, `snow`, `swamp`, `taiga`),
which changes their robe color/texture.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| type      |         | The biome type name. Required.                     | none (required) |


## Examples
```yaml
MakeDesertVillager:
  Skills:
  - setvillagertype{type=desert} @trigger
```


## See Also
- [setvillagerprofession](Skills-Mechanics-setvillagerprofession) — sets the villager's job/outfit.
