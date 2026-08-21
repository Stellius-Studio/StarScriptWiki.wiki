## Description
A parabolic arc of block locations between `c1=` and `c2=`, peaking `dy=` above (or below, if
negative) the midpoint. `r=` expands each sampled point into a tube of that radius; `r=0`
(default) gives a bare curve of single points.

`c1=`/`c2=` each accept `[world,]x,y,z` (world defaults to the caster's world if omitted) or an
`@targeter` expression, resolved to its first location.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| c1 | | Start point: `[world,]x,y,z` or `@targeter` | required |
| c2 | | End point: `[world,]x,y,z` or `@targeter` | required |
| dy | | Vertical offset of the arc's peak above the midpoint | 0 |
| r | | Tube radius around each sampled point | 0 (bare points) |
| points | | Number of samples along the curve | 16 |


## Examples
```yaml
# A fireball arc from the caster to the target, 6 blocks high at the peak.
FireballArc:
  Skills:
  - particle{p=flame} @arc{c1=@self;c2=@target;dy=6;r=1}
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
