## Description
Removes one NBT tag from the caster's/target's main-hand item.


## Attributes
| Attribute | Aliases | Description                                                                        | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name                                                                          | none (required) |
| custom    |         | `true` removes from StarScript's own custom NBT sub-compound instead of the item's real vanilla components | false |
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |


## Examples
```yaml
Skills:
- removenbt{custom=true;key=owner} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
