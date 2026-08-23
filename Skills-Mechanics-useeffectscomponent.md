## Description
Sets movement effects applied while using this item, such as drawing a bow/crossbow.


## Attributes
| Attribute            | Aliases | Description                                                              | Default |
|-----------------------|---------|----------------------------------------------------------------------------------|---------|
| slot                  |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| cansprint             |         | Whether the holder can sprint while using the item                               | false   |
| speedmultiplier       |         | Movement speed multiplier while using, clamped 0.0-1.0                           | 0.2     |
| interactvibrations    |         | Whether using the item emits interaction sculk vibrations                        | true    |


## Examples
```yaml
MakeAgileCrossbow:
  Skills:
  - useeffectscomponent{cansprint=true;speedmultiplier=0.6} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
