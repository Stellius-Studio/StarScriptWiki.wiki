## Description
Reads one BlockData state's raw string value (e.g. `north`, `true`, `3`) from the block at the
target location into a skill variable (`<skill.var.NAME>`). With `all=true`, reads every state
instead, as one comma-joined `key=value,key2=value2` string — the same format
[mergeblockdata](Skills-Mechanics-mergeblockdata)'s `data=` bracket content uses, so the dump can
be pasted straight back into a `mergeblockdata`/`swapblock` line's material string.


## Attributes
| Attribute | Aliases | Description                                        | Default |
|-----------|---------|------------------------------------------------------------|---------|
| key       |         | The state name. Required unless `all=true`.                   | none (required) |
| var       |         | The skill-variable name to write the result into             | the `key` value (or `blockstate` when `all=true`) |
| all       |         | Ignore `key=` and dump every state instead, comma-joined into `var=` | false |

Alias: `getblockdatatag`.


## Examples
```yaml
Skills:
- getblockstate{key=facing;var=facing} @targetlocation
- message{m="Facing: <skill.var.facing>"} @trigger
```

```yaml
# Dumps every state, e.g. facing=east,half=top,shape=straight,waterlogged=false.
Skills:
- getblockstate{all=true;var=dump} @targetlocation
- message{m="<skill.var.dump>"} @trigger
```


## Aliases
`getblockdatatag`
