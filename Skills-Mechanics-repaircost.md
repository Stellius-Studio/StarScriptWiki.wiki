## Description
Sets, adds to, or removes from an item's anvil repair cost (the "Prior Work Penalty").


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| amount    |         | Amount to set/add/remove                                                         | 0 (required) |
| mode      |         | `set`, `add`, or `remove`                                                        | set     |

The resulting repair cost is never allowed to go below 0.


## Examples
```yaml
ResetRepairCost:
  Skills:
  - repaircost{amount=0;mode=set} @self
```

```yaml
PenalizeRepair:
  Skills:
  - repaircost{amount=1;mode=add} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
