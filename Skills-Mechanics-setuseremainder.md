## Description
Sets the item this item turns into after being fully used or consumed (e.g. a full milk bucket
leaving behind an empty bucket).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| item      | i, material, mat, m, type, t | Material name of the resulting remainder item                                    | none (required) |


## Examples
```yaml
MakeCustomBrew:
  Skills:
  - setuseremainder{item="GLASS_BOTTLE"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
