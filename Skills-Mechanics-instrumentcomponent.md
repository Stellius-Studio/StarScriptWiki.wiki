## Description
Sets a goat-horn item's played instrument.


## Attributes
| Attribute  | Aliases | Description                                                              | Default |
|------------|---------|----------------------------------------------------------------------------------|---------|
| slot       |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| instrument |         | Namespaced instrument key (e.g. `minecraft:ponder_goat_horn`)                    | none (required) |


## Examples
```yaml
MakeSeekGoatHorn:
  Skills:
  - instrumentcomponent{instrument="minecraft:seek_goat_horn"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
