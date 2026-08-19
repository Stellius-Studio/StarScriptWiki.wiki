## Description
Reads one NBT tag from the tile entity at the target location into a skill variable
(`<skill.var.NAME>`). With `all=true`, reads every top-level tag instead, as one comma-joined
`key=value,key2=value2` skill variable.


## Attributes
| Attribute | Aliases | Description                                                            | Default |
|-----------|---------|-------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name. Required unless `all=true`.                                | none (required) |
| type      |         | `byte`/`short`/`int`/`long`/`float`/`double`/`string`/`boolean`/`uuid`. Ignored when `all=true`. | string  |
| var       |         | The skill-variable name to write the result into                               | the `key` value (or `blocknbt` when `all=true`) |
| all       |         | Ignore `key=`/`type=` and dump every top-level tag instead, comma-joined into `var=` | false |


## Examples
```yaml
Skills:
- getblocknbt{key=CustomName;var=chestName} @targetlocation
- message{m="Chest name: <skill.var.chestName>"} @trigger
```

```yaml
# Dumps every top-level tag on the tile entity, e.g. CustomName="Loot",Lock="key123".
Skills:
- getblocknbt{all=true;var=dump} @targetlocation
- message{m="<skill.var.dump>"} @trigger
```
A compound-typed tag's value in the dump is its own nested NBT-Json rendering (not flattened);
a list-typed tag's value is reported as `[list:TYPE]` rather than its contents — read a specific
list with `key=`/`type=` (or, for a whole list, cycle through it with a numeric index/`type=` and
a separate skill loop) instead.


## Aliases
None.
