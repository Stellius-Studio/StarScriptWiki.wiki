## Description
Sets a crossbow item's charged/loaded projectiles.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| items     |         | CSV of material names to load as charged projectiles (e.g. `ARROW,FIREWORK_ROCKET`) | none (required) |


## Examples
```yaml
PreloadCrossbow:
  Skills:
  - setchargedprojectiles{items="ARROW"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
