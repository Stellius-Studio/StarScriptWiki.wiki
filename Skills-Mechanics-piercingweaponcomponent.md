## Description
Marks an item as a piercing (trident-style) weapon, whose hits pass through multiple entities.


## Attributes
| Attribute       | Aliases | Description                                                              | Default |
|-----------------|---------|----------------------------------------------------------------------------------|---------|
| slot            |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| dealsknockback  |         | Whether hits apply knockback                                                     | true    |
| dismounts       |         | Whether hits dismount the target's rider                                         | false   |
| sound           |         | Namespaced sound key played on throw/trigger                                     | none    |
| hitsound        |         | Namespaced sound key played on hit                                               | none    |


## Examples
```yaml
MakeCustomTrident:
  Skills:
  - piercingweaponcomponent{dealsknockback=true;dismounts=true;hitsound="minecraft:item.trident.hit"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
