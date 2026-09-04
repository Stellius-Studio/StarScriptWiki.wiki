## Description
True if the caster's main-hand item's material is transparent.

> **Note:** this is backed by `Material#isTransparent()`, which Paper's own API marks
> `@Deprecated(forRemoval = true)` with no designated replacement, so treat results as best-effort.


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="is transparent"} @trigger ?isitemtransparent
```


## Aliases
None.
