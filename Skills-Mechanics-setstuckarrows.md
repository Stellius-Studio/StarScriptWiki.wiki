## Description
Sets how many arrows are visibly stuck in the target's body (`LivingEntity#setArrowsInBody`).
Skript's "arrows stuck in ...". Read the current count with the
[`<script.stuckarrows>`](Skills-Placeholders) placeholder.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| amount    | a       | Number of arrows to show stuck (clamped to ≥ 0) | 0 |


## Examples
```yaml
Pincushion:
  Skills:
  - setstuckarrows{amount=8} @target

CleanUp:
  Skills:
  - setstuckarrows{amount=0} @self
```


## Aliases
`stuckarrows`, `setarrowsinbody`
