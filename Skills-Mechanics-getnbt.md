## Description
Reads one NBT tag from the caster's/target's item into a skill variable
(`<skill.var.NAME>`). With `all=true`, reads every top-level tag instead, as one comma-joined
`key=value,key2=value2` skill variable.


## Attributes
| Attribute | Aliases | Description                                                                          | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name. Required unless `all=true`.                                              | none (required) |
| type      |         | `byte`/`short`/`int`/`long`/`float`/`double`/`string`/`boolean`/`uuid`. Ignored when `all=true`. | string  |
| var       |         | The skill-variable name to write the result into                                            | the `key` value (or `nbt` when `all=true`) |
| custom    |         | `true` reads from StarScript's own custom NBT sub-compound instead of the item's real vanilla components | false |
| all       |         | Ignore `key=`/`type=` and dump every top-level tag instead, comma-joined into `var=`          | false |
| slot      |         | Which item to read from — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |


## Examples
```yaml
Skills:
- getnbt{key=owner;type=string;var=itemOwner} @trigger
- message{m="Owner: <skill.var.itemOwner>"} @trigger
```

```yaml
# Dumps every top-level tag on the item's real vanilla NBT.
Skills:
- getnbt{all=true;var=dump} @trigger
- message{m="<skill.var.dump>"} @trigger
```
`custom=true` combines with `all=true` to dump StarScript's own custom sub-compound instead. A
compound-typed tag's value in the dump is its own nested NBT-Json rendering (not flattened); a
list-typed tag's value is reported as `[list:TYPE]` rather than its contents — read a specific
list with `key=`/`type=` instead.


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
