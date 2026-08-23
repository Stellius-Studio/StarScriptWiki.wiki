## Description
Overrides an item's client-side model key, independent of its custom model data.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| model     |         | Namespaced model key (e.g. `mynamespace:custom_sword`)                           | none (required) |


## Examples
```yaml
MakeResourcePackSword:
  Skills:
  - setitemmodel{model="mynamespace:custom_sword"} @self
```


## Aliases
None.


## See Also
- [itemfakemodel](Skills-Mechanics-itemfakemodel) — the client-side-only illusion counterpart (fakes the model to a chosen audience without changing the real item).
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
