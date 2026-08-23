## Description
Makes an item immune to a whole damage-type tag when worn (armor) or held.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| tag       |         | Damage-type tag key the item is resistant to (e.g. `minecraft:is_fire`)          | none (required) |


## Examples
```yaml
MakeFireproofArmor:
  Skills:
  - setdamageresistant{slot=chest;tag="minecraft:is_fire"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
