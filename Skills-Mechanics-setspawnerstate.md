## Description

Updates the supplied settings of a vanilla creature-spawner block. Omitted
settings remain unchanged. All supplied values and the resulting min/max delay
interval are validated before the block snapshot is changed and committed.

Requires a loaded chunk and a vanilla creature spawner at the target location.
Does not load chunks or modify named MythicMobs spawners, trial spawners, or
spawner minecarts. Works on Paper and Spigot. Runs synchronously; direct
off-main calls fail. A rejected block-state update returns `ERROR`.

## Attributes

All values support runtime placeholders and must fit a whole-number Java integer.
At least one setting must be supplied.

| Attribute | Description | Default |
|-----------|-------------|---------|
| delay | Current delay in ticks; at least `-1`. `-1` requests a random reset within the delay interval. | Unchanged |
| mindelay | Minimum delay in ticks; nonnegative and no greater than the resulting maximum. | Unchanged |
| maxdelay | Maximum delay in ticks; greater than zero and at least the resulting minimum. | Unchanged |
| count | Number of attempted spawns; nonnegative. | Unchanged |
| spawnrange | Spawn-area range; nonnegative. | Unchanged |
| playerrange | Native required-player-range setting. Paper 1.21.11 treats values at or below zero as always active when players are online. | Unchanged |
| maxnearby | Nearby-entity limit; nonnegative. | Unchanged |

## Examples

```yaml
ConfigureVanillaSpawner:
  Skills:
  - setspawnerstate{mindelay=100;maxdelay=200;count=2;spawnrange=3} @targetedLocation
```

Aim at a vanilla creature-spawner block to update it.

## Aliases

None.

## See Also

- [isspawneractivated](Skills-Conditions-isspawneractivated)
