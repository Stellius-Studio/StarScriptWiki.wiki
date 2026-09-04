## Description
For each inherited targeted location, scans vertically for the topmost fluid surface within
`maxup=`/`maxdown=` blocks. `types=` filters which fluid materials count. Locations with no
matching fluid found in range contribute nothing, so output count can be less than input count.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| maxup | | Blocks to scan upward from the inherited location | 16 |
| maxdown | | Blocks to scan downward from the inherited location | 16 |
| types | | CSV of fluid materials to match | `WATER,LAVA` |


## Examples
```yaml
# Extinguish anything standing on the water surface below the caster.
ExtinguishOnWater:
  Skills:
  - extinguish @fluidsurface{maxdown=32} @self
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
