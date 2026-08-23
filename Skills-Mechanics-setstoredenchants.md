## Description
Sets an enchanted book's stored enchantments (the `STORED_ENCHANTMENTS` component).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| enchants  |         | `;`-delimited `key,level` pairs (e.g. `sharpness,5;unbreaking,3`)                | none (required) |


## Examples
```yaml
MakeMaxedEnchantedBook:
  Skills:
  - setstoredenchants{enchants="sharpness,5;unbreaking,3;mending,1"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
