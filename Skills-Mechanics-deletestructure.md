## Description
Deletes a saved structure template's file and unregisters it.


## Attributes
| Attribute | Aliases | Description             | Default |
|-----------|---------|-------------------------------|---------|
| id        |         | The structure's namespaced key   | none (required) |


`id=` is resolved each time the mechanic runs, so it accepts placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- deletestructure{id=myplugin:arena1}
```


## Aliases
None.
