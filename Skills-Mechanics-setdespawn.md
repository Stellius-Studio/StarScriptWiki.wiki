## Description
Overrides an entity's natural-despawn behaviour.

`PERSISTENT` is a superset of `FALSE` — it also marks the entity persistent
([persistent](Skills-Mechanics-persistent)), so it survives what `persistent{state=true}` covers
too. Use `setdespawn{despawn=false}` alone if you only want to disable distance-based despawn
without the full persistence guarantee.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| despawn | | `TRUE` (despawns naturally when far from players), `FALSE` (never despawns from distance alone), `PERSISTENT` (`FALSE` + [persistent](Skills-Mechanics-persistent)) | `TRUE` |


## Examples
```yaml
PreventDespawn:
  Skills:
  - setdespawn{despawn=false} @self

FullyPersistentBoss:
  Skills:
  - setdespawn{despawn=persistent} @self
```


## Aliases
None.


## See Also
- [persistent](Skills-Mechanics-persistent) — the narrower persistence-only primitive `PERSISTENT` wraps.
- [ageentity](Skills-Mechanics-ageentity) — controls a dropped item's despawn TIMER, a related but distinct concept from whether it despawns at all.
