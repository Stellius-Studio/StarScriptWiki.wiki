## Description
Living entities within `radius=` carrying the real vanilla `CanJoinRaid` NBT tag. With
`RaidID=`/`id=` set, additionally requires the `RaidId` NBT tag to match exactly; without it,
matches any entity with `CanJoinRaid=true` regardless of which raid.

Both tags exist only in NBT — there is no Bukkit API exposing them — so this reads real mob NBT
directly, the same way any other MythicMobs-specific mechanic in this plugin does.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| radius | r | Search radius around the caster | 32 |
| RaidID | id | Exact raid ID to filter to | any raid |


## Examples
```yaml
BuffRaiders:
  Skills:
  - potion{type=strength;duration=200} @raider{radius=48}
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
