## Description
Marks the container (chest, barrel, shulker box, dispenser, etc.) at the target location as a
loot chest. The first time a player opens it, it is filled with a fresh roll of `table=`,
resolved the same vanilla-first, MythicMobs-fallback way
[`rolllootable`](Skills-Mechanics-rolllootable) resolves its own `table=`. The opening player's
luck is passed to the table, and items land in random slots like a vanilla dungeon chest.

With `respawn=` left at its default of `0`, the chest only ever rolls once; after that first
open it behaves like a normal container. A positive tick count makes it roll again once that
many ticks have passed since the last roll.

Marking a container again replaces its marker and starts it fresh. On a double chest, mark
either half: the whole chest is filled, whichever half is opened.


## Shared and per-player chests
By default a loot chest is **shared**: it has one inventory and one timer, so the first player
to open it after a refill gets the loot.

With `perplayer=true` every player gets their own roll, their own contents and their own
respawn wait. Nobody can empty the chest for anyone else, and a player may leave items in it
and find them again later.

- The block's real inventory is never used, so hoppers and other players see nothing in it.
- Each player's contents are stored on the block and survive restarts.
- Breaking the block drops nothing from players' personal contents. A player who has the chest
  open at that moment receives what they were looking at.


## Refilling
`refill=` decides what a due refill does to items still in the chest:

- `always` (default): the contents are cleared and replaced, including anything players put
  in themselves.
- `empty`: the chest only rolls again once it has been emptied, so nothing is ever wiped.

The wait uses the world's game clock, which only moves forward while the world is loaded.
`/time set`, `/time add` and sleeping through the night do not shorten or lengthen it. Chests
marked by an older version keep the wait they had already served.


## Storage
The marker is written into the container's own block data, so it **survives server restarts**
without any separate StarScript storage file, and it is removed when the block is.


## Config
| Attribute | Aliases  | Description | Default |
|-----------|----------|-------------|---------|
| table     |          | The table to roll: same vanilla-first/MythicMobs-fallback grammar as [`rolllootable`](Skills-Mechanics-rolllootable)'s `table=`. Accepts placeholders. | (required) |
| respawn   |          | Ticks between re-rolls. `0` means roll once, never again. Accepts placeholders. | `0` |
| perplayer | personal | `true` gives every player their own roll, contents and wait. | `false` |
| refill    |          | `always` replaces the contents on a refill; `empty` only refills an emptied chest. | `always` |
| scatter   | random   | `true` places items in random slots; `false` fills from the first slot. | `true` |


## Examples
```yaml
# A one-shot dungeon chest.
Skills:
- marklootchest{table=chests/simple_dungeon} ~onSignal
```

```yaml
# Resets every real-life day (20 ticks/sec * 60 * 60 * 24), but never wipes leftovers.
Skills:
- marklootchest{table=chests/simple_dungeon;respawn=1728000;refill=empty} ~onSignal
```

```yaml
# A reward crate everyone can loot once an hour, each with their own roll.
Skills:
- marklootchest{table=RaidRewardCrate;respawn=72000;perplayer=true} ~onSignal
```

```yaml
# Tell the player how long is left on the chest they are looking at.
Skills:
- getlootchest{var=crate} @targetblock
- message{m="<gray>Refills in <skill.var.crate-remaining> ticks."} @self
```


## See Also
- [`unmarklootchest`](Skills-Mechanics-unmarklootchest): removes the marker, turning the container back into a plain one.
- [`getlootchest`](Skills-Mechanics-getlootchest): read a marked chest's table and time until its next refill.
- [`islootchest`](Skills-Conditions-islootchest): check whether a block is a marked chest.
- [`~onLootChestRoll`](Skills-Triggers-lootChestRoll): react to, edit or cancel a roll.
- [`rolllootable`](Skills-Mechanics-rolllootable): roll a table on demand from a skill line, instead of on container open.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate): edit loot as it naturally generates, rather than pre-marking a specific container.
