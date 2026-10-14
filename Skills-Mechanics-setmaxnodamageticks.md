## Description

Sets a living entity's maximum damage-immunity duration. This controls the
maximum duration used for subsequent hits; it leaves the current immunity
countdown unchanged. MythicMobs' native `setNoDamageTicks` changes that current
countdown instead.

Works on Paper and Spigot. Without a targeter, uses the caster. Runs synchronously;
direct off-main calls fail. Invalid values fail before changing the entity.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| ticks | t | Nonnegative whole-number maximum; supports runtime placeholders. | `20` |

## Examples

```yaml
ShorterHitImmunity:
  Skills:
  - setmaxnodamageticks{ticks=10} @self
```

## Aliases

None.
