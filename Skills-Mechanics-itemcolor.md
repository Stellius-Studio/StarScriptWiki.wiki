## Description
Recolors leather armor, potions, or maps via a hex `RRGGBB` color. Fails with an invalid-config
result if the targeted item's type doesn't support coloring (e.g. a plain block item).


## Attributes
| Attribute | Aliases | Description                                                        | Default |
|-----------|---------|-------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| color     | c       | The hex color to apply, e.g. `FF0000` (with or without a leading `#`) | FFFFFF  |


## Examples
```yaml
RedLeatherArmor:
  Skills:
  - itemcolor{slot=chest;color=FF0000} @self
```

```yaml
BluePotion:
  Skills:
  - itemcolor{color=0000FF} @self
```


## Aliases
- [x] recolor


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
