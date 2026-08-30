## Description
Makes the target **Axolotl** play dead, or stop. MythicMobs only has the `isplayingdead`
condition — this is the matching setter. Non-axolotl targets fail with `INVALID_TARGET`.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| state     |         | `true` to start playing dead, `false` to stop | true |


## Examples
```yaml
FeignDeath:
  Skills:
  - playdead{state=true} @self
  - playdead{state=false} @self ~onTimer:100
```


## Aliases
`axolotlplaydead`
