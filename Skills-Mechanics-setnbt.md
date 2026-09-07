## Description
Writes one NBT tag on the caster's/target's item.

Use `custom=true` for your own tags, such as `owner` or `charge`. They are stored
under `starscript-custom` inside `minecraft:custom_data`. The default mode writes
registered vanilla components, such as `minecraft:rarity`.


## Attributes
| Attribute | Aliases | Description                                                                        | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name                                                                          | none (required) |
| value     |         | The value to write (parsed according to `type=`)                                            | none (required) |
| type      |         | `byte`/`short`/`int`/`long`/`float`/`double`/`string`/`boolean`/`uuid`                      | string  |
| custom    |         | `true` writes into StarScript's own custom NBT sub-compound instead of the item's real vanilla components | false |
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |


## Examples
```yaml
Skills:
- setnbt{custom=true;key=owner;value="<caster.name>";type=string} @self
```

```yaml
Skills:
- setnbt{key=charge;value=5;type=int;custom=true} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
