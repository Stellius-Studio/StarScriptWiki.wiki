## Description
Reads one BlockData state's raw string value (e.g. `north`, `true`, `3`) from the block at the
target location into a skill variable (`<skill.var.NAME>`).


## Attributes
| Attribute | Aliases | Description                                        | Default |
|-----------|---------|------------------------------------------------------------|---------|
| key       |         | The state name                                               | none (required) |
| var       |         | The skill-variable name to write the result into             | the `key` value |

Alias: `getblockdatatag`.


## Examples
```yaml
Skills:
- getblockstate{key=facing;var=facing} @targetlocation
- message{m="Facing: <skill.var.facing>"} @trigger
```


## Aliases
`getblockdatatag`
