## Description
True if the caster's main-hand item's legacy single-int custom model data equals `value=`. Uses
the legacy `ItemMeta` field, not the modern list-based component. Distinct from
`hascustommodeldata`, which only checks presence, not a specific value.


## Attributes
| Attribute | Aliases | Description        | Default |
|-----------|---------|-------------------------|---------|
| value     |         | The integer value to compare against | none (required) |


## Examples
```yaml
Skills:
- message{m="<aqua>CMD matches."} @trigger ?custommodeldataequals{value=14001}
```


## Aliases
None.
