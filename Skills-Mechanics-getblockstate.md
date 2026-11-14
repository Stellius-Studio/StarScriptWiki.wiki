## Description
Reads one BlockData state value (e.g. `north`, `true`, `3`) from the block at the target location
into a skill variable (`<skill.var.NAME>`). The default output type is `string`, including for
numeric and boolean block states. Set `type` (alias `t`) to explicitly define the variable's
datatype, for example `t=int` for a numeric variable that Mythic's variable math can modify.

With `all=true`, reads every state instead, as comma-joined `key=value,key2=value2` text, the same format
[mergeblockdata](Skills-Mechanics-mergeblockdata)'s `data=` bracket content uses, so the dump can
be pasted straight back into a `mergeblockdata`/`swapblock` line's material string.


## Attributes
| Attribute | Aliases | Description                                        | Default |
|-----------|---------|------------------------------------------------------------|---------|
| key       |         | The state name. Required unless `all=true`.                   | none (required) |
| var       |         | The skill-variable name to write the result into             | the `key` value (or `blockstate` when `all=true`) |
| type      | t       | The stored variable's datatype: `string`/`str`, `int`/`integer`, `long`, `float`, `double`, or `boolean`/`bool`. Type names are case-insensitive. | string |
| all       |         | Ignore `key=` and dump every state instead, comma-joined into `var=` | false |

Alias: `getblockdatatag`.

An explicit type converts the complete result before replacing the variable, including its
previous datatype. Unknown types, missing states, and values that cannot be converted return
`INVALID_CONFIG` without changing an existing variable or creating a new one. Boolean
conversion accepts only `true` or `false`; integer conversion requires a whole number in range.

With `all=true`, keep the default `string` type (or specify `t=string`) to retain the state
dump. An incompatible explicit conversion, such as `all=true;t=int`, fails in the same way.


## Examples
```yaml
Skills:
- getblockstate{key=facing;var=facing} @targetlocation
- message{m="Facing: <skill.var.facing>"} @trigger
```

Read and increment the same numeric variable, then write it back. These lines assume the
skill already targets a block with `segment_amount`, such as leaf litter. The guard prevents
incrementing past its maximum of four:

```yaml
Skills:
- getblockstate{key=segment_amount;var=segment_amount;t=int}
- addvar{var=skill.segment_amount;a=1} @self ?varinrange{var=skill.segment_amount;val=<4}
- setblockstate{key=segment_amount;value=<skill.var.segment_amount>;physics=false}
```

Native Mythic `addvar` accepts entity targets, so `@self` makes the arithmetic run even when
the skill inherits only a block-location target. The getter and setter keep using the inherited
block target. No intermediate variable or `setvar` conversion is needed.

```yaml
# Dumps every state, e.g. facing=east,half=top,shape=straight,waterlogged=false.
Skills:
- getblockstate{all=true;var=dump} @targetlocation
- message{m="<skill.var.dump>"} @trigger
```


## Aliases
`getblockdatatag`
