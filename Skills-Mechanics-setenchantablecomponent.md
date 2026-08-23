## Description
Sets the "enchantment value" that governs how enchantable an item is — higher values offer
more/better enchantments at an enchanting table.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| value     |         | Enchantment value (minimum 1)                                                    | 1 (required) |


## Examples
```yaml
MakeHighlyEnchantableItem:
  Skills:
  - setenchantablecomponent{value=25} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
