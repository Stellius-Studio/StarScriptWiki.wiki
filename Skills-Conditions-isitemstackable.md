## Description
True if the caster's main-hand item's max stack size matches `max=` (default `>1`, so the
un-configured case reads as "is it stackable at all" — the same as before this condition
supported a range).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| max | | Max-stack-size range to match (e.g. `>1`, `<=16`, `1`) | `>1` |


## Examples
```yaml
Skills:
- message{m="is stackable"} @trigger ?isitemstackable

# Exactly non-stackable items only.
- message{m="unique item"} @trigger ?maxstacksize{max=1}
```


## Aliases
`maxstacksize`
