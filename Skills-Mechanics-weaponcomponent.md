## Description
Sets an item's melee-weapon properties: durability cost per attack and how long it disables
shield blocking on hit.


## Attributes
| Attribute       | Aliases | Description                                                              | Default |
|-----------------|---------|---------------------------------------------------------------------------------|---------|
| slot            |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| itemdamage      |         | Durability damage taken per attack (minimum 0)                                  | 1       |
| disableblocking |         | Seconds a shield block is disabled for when hit by this weapon                  | 0       |


## Examples
```yaml
MakeShieldBreakerSword:
  Skills:
  - weaponcomponent{itemdamage=2;disableblocking=3.0} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
