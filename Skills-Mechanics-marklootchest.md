## Description
Marks the container (chest, barrel, shulker box, dispenser, etc.) at the target location as a
loot chest. The first time any player opens it, its contents are cleared and replaced with a
fresh roll of `table=` — resolved the same vanilla-first, MythicMobs-fallback way
[`rolllootable`](Skills-Mechanics-rolllootable) resolves its own `table=`.

With `respawn=` left at its default of `0`, the chest only ever rolls once — after that first
open it behaves like a completely normal container forever. Setting `respawn=` to a positive
tick count makes it re-roll (clearing and replacing whatever's currently inside, including
anything a player put in themselves) once that many ticks have passed since the last roll,
mirroring vanilla dungeon loot chests' "resets after some time" behavior.

The marker is written directly into the container's own tile-entity NBT — the same real,
on-disk data Minecraft itself persists for every block entity — so it **survives server
restarts** without any separate StarScript storage file. This includes the last-rolled
timestamp, so a `respawn=` countdown correctly resumes after a reboot instead of resetting.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| table     | The table to roll — same vanilla-first/MythicMobs-fallback grammar as [`rolllootable`](Skills-Mechanics-rolllootable)'s `table=`. | (required) |
| respawn   | Ticks between re-rolls. `0` means roll once, never again. | `0` |


## Examples
```yaml
# A one-shot dungeon chest.
Skills:
- marklootchest{table=chests/simple_dungeon} ~onSignal
```

```yaml
# Resets every real-life day (20 ticks/sec * 60 * 60 * 24).
Skills:
- marklootchest{table=chests/simple_dungeon;respawn=1728000} ~onSignal
```

```yaml
# A MythicMobs DropTables: entry, for a fully custom crate.
Skills:
- marklootchest{table=RaidRewardCrate} ~onSignal
```


## See Also
- [`unmarklootchest`](Skills-Mechanics-unmarklootchest) — removes the marker, turning the container back into a plain one.
- [`rolllootable`](Skills-Mechanics-rolllootable) — roll a table on demand from a skill line, instead of on container open.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) — edit loot as it naturally generates, rather than pre-marking a specific container.
