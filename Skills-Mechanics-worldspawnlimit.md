## Description

Sets a world's vanilla spawn cap for one spawn category, or restores its
server-wide default. This controls vanilla spawning rather than MythicMobs'
named spawners. It does not remove existing mobs or guarantee an exact total
entity count.

Works on Paper and Spigot. Runs synchronously and refuses direct off-main calls.
The world must already be loaded. Settings are runtime state and should be
reapplied after a restart if needed.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| world | Loaded world name; supports runtime placeholders. | Caster's or target's world |
| category | A `SpawnCategory` name, such as `monster`, `animal`, `ambient`, or `water_animal`. Case-insensitive; supports placeholders. `misc` is unsupported. | Required |
| action | `set` or `reset`. Reset ignores `limit`. | `set` |
| limit | Whole-number cap at least `-1`; supports runtime placeholders. `-1` uses the server default. | Required for set |

Unknown categories, invalid limits, and invalid actions fail without changing
the world. Location targeters use the target location's world.

## Examples

```yaml
LowerMonsterCap:
  Skills:
  - worldspawnlimit{world=world;category=monster;limit=30}
```

```yaml
RestoreMonsterCap:
  Skills:
  - worldspawnlimit{world=world;category=monster;action=reset}
```

## Aliases

None.
