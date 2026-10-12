## Description
Use `instarregion` or `ssinregion` to check whether the caster is inside the given (or, if `id=` is omitted, any)
persisted region.

MythicMobs already owns the native `inregion` condition name. That name selects its own
region condition before StarScript's custom condition can load. Use an explicit alias
for StarScript persisted bounds; the native MythicMobs condition keeps its existing behavior.


## Attributes
| Attribute | Aliases | Description                                        | Default |
|-----------|---------|-----------------------------------------------------------|---------|
| id        |         | The region's id to check; omit to check "inside any region" | any region |


## Examples
```yaml
Skills:
- message{m="You're in the spawn area!"} @trigger ?instarregion{id=spawn_area}
```

```yaml
Skills:
- message{m="You're inside a claimed region."} @trigger ?instarregion
```


## Aliases
`instarregion`, `ssinregion`. Use these explicit names for StarScript's persisted-region check.
