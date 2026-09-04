## Description
Counts online players in the target location's world, and optionally how many of them also pass
a real MythicMobs/StarScript condition string, into skill variables.

Keep `condition=` to a single simple condition token (e.g. `condition=issleeping` or
`condition=gamemode{mode=SURVIVAL}`), since a `compound{...}` expression relies on pre-escaping this
nested config value doesn't go through, so it isn't guaranteed to parse correctly here.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| condition |         | A real condition string to filter by (a single simple token)                | none (counts all online players) |
| var       |         | Skill-variable name for the matching count                                  | count |
| totalvar  |         | Skill-variable name to also receive the world's total online player count, regardless of `condition=` | none (not written) |


## Examples
```yaml
Skills:
- countplayers{condition=issleeping;var=sleeping;totalvar=online} @targetedLocation
- message{m="<aqua><skill.var.sleeping>/<skill.var.online> players sleeping"} @self
```


## Aliases
None.
