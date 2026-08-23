## Description
Overrides the resource-pack-defined style key used to render this item's tooltip.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| style     |         | Namespaced tooltip style key (e.g. `mynamespace:fancy_tooltip`)                  | none (required) |


## Examples
```yaml
MakeFancyTooltipItem:
  Skills:
  - settooltipstyle{style="mynamespace:fancy_tooltip"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
