## Description
Sets an item's food properties (nutrition, saturation, and whether it can always be eaten
regardless of hunger).


## Attributes
| Attribute    | Aliases | Description                                                          | Default |
|--------------|---------|-----------------------------------------------------------------------------|---------|
| slot         |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| nutrition    |         | Hunger points restored on eating                                            | 0 (required) |
| saturation   |         | Saturation restored on eating                                               | 0.0 (required) |
| canalwayseat |         | Whether the item can be eaten even at full hunger                           | false   |


## Examples
```yaml
MakeGoldenApplePlus:
  Skills:
  - foodcomponent{nutrition=8;saturation=12.8;canalwayseat=true} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
