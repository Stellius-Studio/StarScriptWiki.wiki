## Description
Overrides the damage type used when this item damages something directly (e.g. a mace-smash
hit). Requires Minecraft 1.21.11+.


## Attributes
| Attribute  | Aliases | Description                                                              | Default |
|------------|---------|----------------------------------------------------------------------------------|---------|
| slot       |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| damagetype |         | Namespaced damage-type key (e.g. `minecraft:mace_smash`)                         | none (required) |


## Examples
```yaml
MakeCustomDamageWeapon:
  Skills:
  - setdamagetypecomponent{damagetype="minecraft:mace_smash"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
