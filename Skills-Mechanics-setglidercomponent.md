## Description
Marks or unmarks an item as an elytra-like glider (a flag-only component with no other fields).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| state     |         | `true` marks the item as a glider, `false` clears it                             | true    |


## Examples
```yaml
MakeCustomElytra:
  Skills:
  - setglidercomponent{slot=chest} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
