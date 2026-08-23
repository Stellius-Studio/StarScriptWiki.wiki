## Description
Sets the minimum attack "charge" (windup fraction) needed before this item deals a
fully-charged attack (mace-style).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| charge    |         | Minimum charge fraction needed, clamped 0.0-1.0                                  | 1.0     |


## Examples
```yaml
MakeQuickChargeMace:
  Skills:
  - setminattackcharge{charge=0.5} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
