## Description
Sets the cooldown applied after using this item, optionally sharing that cooldown across
multiple different items via a cooldown group.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| seconds   |         | Cooldown length in seconds (minimum 0.05)                                        | 1.0 (required) |
| group     |         | Namespaced cooldown-group key shared across multiple items                       | none    |


## Examples
```yaml
MakeSlowRelic:
  Skills:
  - usecooldowncomponent{seconds=30;group="mynamespace:relics"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
