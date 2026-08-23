## Description
Hides an item's whole tooltip, or hides individual data-component lines from it (e.g. hiding
the enchantment list while keeping the rest of the tooltip visible).


## Attributes
| Attribute        | Aliases | Description                                                          | Default |
|-------------------|---------|-----------------------------------------------------------------------------|---------|
| slot              |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| hidetooltip       |         | Whether the whole tooltip is hidden                                         | false   |
| hiddencomponents  |         | CSV of data-component registry keys to hide from the tooltip (e.g. `minecraft:trim`) | none |


## Examples
```yaml
HideEnchantmentsFromTooltip:
  Skills:
  - tooltipdisplaycomponent{hiddencomponents="minecraft:enchantments,minecraft:trim"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
