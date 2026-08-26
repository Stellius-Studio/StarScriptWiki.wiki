## Description
Sets the caster's main-hand item's LEGACY single-int custom model data. Distinct from the modern
list-based `custommodeldatacomponent` mechanic — the two use entirely separate `ItemMeta` fields,
so setting one does not change what the other reads. Pairs with `custommodeldataequals` (which
reads this same legacy field), not with `hascustommodeldata` (which checks the modern component).


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-----------------------------------------|---------|
| value     |         | The integer custom model data value, resolved fresh per cast | none (required) |


## Examples
```yaml
Skills:
- setcustommodeldata{value=14001} @self
```


## Aliases
None.
