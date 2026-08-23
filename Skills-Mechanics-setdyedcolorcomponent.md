## Description
Sets a dyeable item's (leather armor, etc.) color via the modern data-component API.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| color     |         | Hex color (`RRGGBB`)                                                             | FFFFFF (required) |


## Examples
```yaml
DyeLeatherArmorPurple:
  Skills:
  - setdyedcolorcomponent{slot=chest;color="8A2BE2"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
