## Description
Reads the [`marklootchest`](Skills-Mechanics-marklootchest) marker of the container at the
target location into skill variables. On a double chest either half answers. For a
per-player chest the timing is the caster's own.

The mechanic fails (and writes `marked=false`) when the target is not a marked container.


## Config
| Attribute | Aliases  | Description | Default |
|-----------|----------|-------------|---------|
| var       | variable | Prefix of the skill variables written. | `lootchest` |


## Skill Variables
With the default `var=lootchest`:

| Variable              | Description |
|-----------------------|-------------|
| `lootchest-marked`    | `true` if the block is a marked container |
| `lootchest-table`     | The table it rolls |
| `lootchest-respawn`   | Its `respawn=` in ticks |
| `lootchest-remaining` | Ticks until the next refill: `0` when a roll is due on the next open, `-1` when it will never roll again |
| `lootchest-due`       | `true` if the next open rolls |
| `lootchest-perplayer` | `true` for a per-player chest |
| `lootchest-refill`    | `always` or `empty` |


## Examples
```yaml
Skills:
- getlootchest{var=crate} @targetblock
- message{m="<gray>Refills in <skill.var.crate-remaining> ticks."} @self
```


## Aliases
`lootchestinfo`


## See Also
- [`marklootchest`](Skills-Mechanics-marklootchest): marks the container.
- [`islootchest`](Skills-Conditions-islootchest): the same check as a condition.
