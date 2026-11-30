## Description
Unregisters a scoreboard objective.


## Attributes
| Attribute | Aliases | Description         | Default |
|-----------|---------|--------------------------|---------|
| id        |         | The objective's id         | none (required) |


`id=` is resolved each time the mechanic runs, so it accepts placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- deleteobjective{id=kills}
```


## Aliases
None.
