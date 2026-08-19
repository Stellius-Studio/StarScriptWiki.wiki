## Description
Reads one NBT tag from the tile entity at the target location into a skill variable
(`<skill.var.NAME>`).


## Attributes
| Attribute | Aliases | Description                                                            | Default |
|-----------|---------|-------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name                                                             | none (required) |
| type      |         | `byte`/`short`/`int`/`long`/`float`/`double`/`string`/`boolean`/`uuid`         | string  |
| var       |         | The skill-variable name to write the result into                               | the `key` value |


## Examples
```yaml
Skills:
- getblocknbt{key=CustomName;var=chestName} @targetlocation
- message{m="Chest name: <skill.var.chestName>"} @trigger
```


## Aliases
None.
