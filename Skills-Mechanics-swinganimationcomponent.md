## Description
Sets the arm-swing animation played when this item is used.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| type      |         | Animation type: `none`, `whack`, `stab`                                          | whack   |
| duration  |         | Animation duration, in ticks                                                     | 6       |


## Examples
```yaml
MakeStabbyDagger:
  Skills:
  - swinganimationcomponent{type=stab;duration=4} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
