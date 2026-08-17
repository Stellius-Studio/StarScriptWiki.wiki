## Description
Sets a villager's profession (e.g. `farmer`, `librarian`, `none`, `nitwit`) — changes their
outfit and (for real professions) resets/regenerates their trade offers the same way a job-site
block assignment does in vanilla.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| profession |        | The profession name (`armorer`, `butcher`, `cartographer`, `cleric`, `farmer`, `fisherman`, `fletcher`, `leatherworker`, `librarian`, `mason`, `nitwit`, `none`, `shepherd`, `toolsmith`, `weaponsmith`). Required. | none (required) |


## Examples
```yaml
MakeLibrarian:
  Skills:
  - setvillagerprofession{profession=librarian} @trigger
```


## See Also
- [setvillagertype](Skills-Mechanics-setvillagertype) — sets the villager's biome type (robe color).
- [addvillagertrade](Skills-Mechanics-addvillagertrade) — add trades directly, independent of profession.
