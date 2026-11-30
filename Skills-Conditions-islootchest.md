## Description
True if the target block is a container marked by
[`marklootchest`](Skills-Mechanics-marklootchest). On a double chest either half answers.

`due=` asks whether the chest would roll on its next open. A per-player chest is judged as
for a player who has never opened it; use [`getlootchest`](Skills-Mechanics-getlootchest) for
one player's own timing.


## Config
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| table     | tables  | Comma-separated table names; only chests rolling one of them match. | any |
| due       |         | `true` matches only chests that roll on their next open, `false` only those that do not. | either |
| perplayer |         | `true` matches only per-player chests, `false` only shared ones. | either |


## Examples
```yaml
Skills:
- message{m="<gold>This is a dungeon loot chest."} @self ?islootchest{table=chests/simple_dungeon}
```

It is a location condition: as a normal condition it checks the block at the caster's
position, and as a target condition it checks the block at the target location.


## Aliases
`lootchest`


## See Also
- [`marklootchest`](Skills-Mechanics-marklootchest) / [`unmarklootchest`](Skills-Mechanics-unmarklootchest)
- [`getlootchest`](Skills-Mechanics-getlootchest): read the same details into skill variables.
