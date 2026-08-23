## Description
Sets an item's kinetic-weapon (mace-style) knockback and dismount properties.


## Attributes
| Attribute            | Aliases | Description                                                              | Default |
|-----------------------|---------|----------------------------------------------------------------------------------|---------|
| slot                  |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| delayticks            |         | Delay in ticks before the kinetic effect can trigger                             | 0       |
| forwardmovement       |         | Forward movement contribution to the kinetic effect                              | 0.0     |
| damagemultiplier      |         | Multiplier applied to kinetic damage                                             | 1.0     |
| sound                 |         | Namespaced sound key played on trigger                                           | none    |
| hitsound              |         | Namespaced sound key played on hit                                               | none    |
| damageconditions      |         | Conditions gating bonus damage — `maxDurationTicks:minSpeed:minRelativeSpeed`     | none    |
| dismountconditions    |         | Conditions gating rider dismount — same syntax as `damageconditions=`            | none    |
| knockbackconditions   |         | Conditions gating knockback — same syntax as `damageconditions=`                 | none    |


## Examples
```yaml
MakeCustomMace:
  Skills:
  - kineticweaponcomponent{delayticks=0;damagemultiplier=1.5;damageconditions="20:0:0.1";knockbackconditions="20:0:0.1"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
