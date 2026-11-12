## Description
Generates a fresh item from a registered MythicMobs item config and stashes it in a skill
variable, without giving or dropping it. Unlike `giveitem`, which generates and gives an item in
one call, this lets other skill lines mutate the generated stack's NBT/lore first. Pair with
`slot=var:NAME` on any NBT or item-component mechanic to mutate the stashed item in place, then
`giveitem{variable=NAME}` to hand it over.


## Attributes
| Attribute  | Aliases | Description                                          | Default |
|-------------|---------|-------------------------------------------------------|---------|
| item        | i, material, mat, m, type, t | The MythicMobs item's internal name, resolved fresh per cast | none (required) |
| amount      | a       | Stack size to generate                                  | 1 |
| var         | variable | Skill-variable name to stash the generated item under      | none (required) |


## Examples
```yaml
Skills:
- generateitem{item=IronIngot;var=ingot}
- setloreline{line="<gray>Freshly forged";slot=var:ingot}
- giveitem{variable=ingot} @trigger
```


## Aliases
None.
