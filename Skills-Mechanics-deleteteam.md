## Description
Unregisters a scoreboard team.


## Attributes
| Attribute | Aliases | Description        | Default |
|-----------|---------|-------------------------|---------|
| id        |         | The team's id             | none (required) |


`id=` is resolved each time the mechanic runs, so it accepts placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- deleteteam{id=red_team}
```


## Aliases
None.
