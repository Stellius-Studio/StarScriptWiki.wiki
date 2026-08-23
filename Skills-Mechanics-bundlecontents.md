## Description
Sets, adds to, or removes from a bundle item's contents. Uses the legacy bundle-meta API rather
than a data component.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| items     |         | CSV of material names, one stack of each item added/removed/set                  | none (required) |
| mode      |         | `set`, `add`, or `remove`                                                        | set     |


## Examples
```yaml
FillAdventurerBundle:
  Skills:
  - bundlecontents{items="COOKED_BEEF,TORCH,ARROW";mode=set} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
