## Description
Sets which materials can repair this item at an anvil.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| items     | item, i, types, type, t, materials, material, mat, m | CSV of material names that can repair this item                                  | none (required) |


## Examples
```yaml
MakeRepairableWithNetherite:
  Skills:
  - setrepairablecomponent{items="NETHERITE_INGOT"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
