## Description
Makes an item act like a totem of undying — consumed to prevent death, running the given
consume effects when triggered.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| effects   |         | `;`-delimited consume effects run when the death protection triggers — same syntax as [consumablecomponent](Skills-Mechanics-consumablecomponent)'s `effects=` | none |


## Examples
```yaml
MakeCustomTotem:
  Skills:
  - deathprotectioncomponent{effects="apply:regeneration,900,1;apply:absorption,100,1;sound:minecraft:item.totem.use"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
