## Description
True if the caster's held item's client-side model key (see `setitemmodel`) equals `value=`.
False (not an error) if the item has no model override set at all.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-----------------------------------------|---------|
| value     |         | The model key to compare against, e.g. `mythic:mug` | none (required) |
| hand      |         | `main` or `off`                           | main |


## Examples
```yaml
Skills:
- message{m="<aqua>Holding the mug model."} @trigger ?itemmodel{value=mythic:mug}
```


## Aliases
None.
