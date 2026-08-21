## Description
Open-air locations within `radius=` matching a light-level range. `light=` filters on
cumulative light (default `>0`); `blocklight=`/`skylight=` each OVERRIDE `light=` when set,
filtering only on that specific light source instead of the combined reading. `onSurface=`
(default true) additionally requires a solid block directly below — set false to include any
matching air block in radius regardless of what's beneath it.

All three light attributes accept range syntax: `>`, `<`, `>=`, `<=`, or an exact value.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| radius | r | Search radius around the caster | 16 |
| light | | Cumulative light level range | `>0` |
| blocklight | | Block-light-only range — overrides `light=` when set | unset |
| skylight | | Sky-light-only range — overrides `light=` when set | unset |
| onSurface | | Require a solid block directly below the candidate | true |


## Examples
```yaml
# All the open air around a torch underground.
FindTorchGlow:
  Skills:
  - particle{p=flame} @lightlevel{radius=8;blocklight=>12;skylight=0;onsurface=false} @self
```

```yaml
# Any nearby area hostile mobs would be permitted to spawn in vanilla.
FindMobSpawnSpots:
  Skills:
  - particle{p=smoke} @lightlevel{radius=16;blocklight=0;skylight=<=7} @self
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
