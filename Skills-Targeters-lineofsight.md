## Description
Every mob within `range=` and unobstructed line of sight of the caster (or `from=`, another
targeter's location) that falls inside a `fov=` degree cone around that origin's facing
direction. `types=` optionally restricts to specific mob types.

Occlusion is a real ray-trace against blocks, so a mob standing behind a wall inside the FOV cone
and range still doesn't count as "in sight."


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| range | | Forward search distance | 16 |
| fov | | Degree width of the sight cone around the origin's facing direction | 110 |
| from | | Another targeter expression to use as the origin instead of the caster | caster |
| types | | CSV of mob types to filter to | any |


## Examples
```yaml
AlertNearbySightedMobs:
  Skills:
  - signal @lineofsight{range=20;fov=90} @self
```

```yaml
# Sight cone from the target's perspective instead of the caster's.
TargetSpotsSomething:
  Skills:
  - message{m="Something's watching you"} @lineofsight{from=target;fov=140} @self
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
