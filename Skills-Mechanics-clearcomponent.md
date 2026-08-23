## Description
Removes the given data component from an item — a generic escape hatch for any data component
not covered by a dedicated mechanic.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| component |         | Namespaced data-component registry key to remove (e.g. `minecraft:food`)         | none (required) |


## Examples
```yaml
StripFoodComponent:
  Skills:
  - clearcomponent{component="minecraft:food"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
