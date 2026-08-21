## Description
Targets in-flight projectile entities within `radius=` of the caster. `types=` filters to
specific real Bukkit projectile type names (not free-form class matching).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| radius | r | Search radius around the caster | 8 |
| types | | CSV of Bukkit `EntityType` names (e.g. `ARROW`, `TRIDENT`, `SNOWBALL`, `FIREBALL`) | any projectile |


## Examples
```yaml
DestroyIncomingArrows:
  Skills:
  - remove @projectiles{radius=10;types=ARROW,SPECTRAL_ARROW}
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
