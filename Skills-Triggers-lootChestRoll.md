## Description
Fires when a [`marklootchest`](Skills-Mechanics-marklootchest) container has rolled its table
for the player opening it, just before the items are placed. The caster is that player;
`@origin` and the default target are the container.

The rolled items are a live list, so [`addlootitem`](Skills-Mechanics-addlootitem),
[`removelootitem`](Skills-Mechanics-removelootitem),
[`clearlootitems`](Skills-Mechanics-clearlootitems) and
[`getlootitems`](Skills-Mechanics-getlootitems) work here exactly as they do on
[`~onLootGenerate`](Skills-Triggers-lootGenerate).

`cancel=true` stops the roll: nothing is placed and the respawn wait does not start, so the
next open tries again.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| table     | Comma-separated table names; only rolls of one of them fire. | any |
| perplayer | `true` fires only for per-player chests, `false` only for shared ones. | either |
| cancel    | `true` cancels the roll. | `false` |


## Skill Variables
| Variable            | Description |
|---------------------|-------------|
| `event-loot-table`  | The table that was rolled |
| `event-loot-count`  | How many stacks were rolled |
| `event-per-player`  | `true` if the roll is one player's own |
| `event-block`       | The container's material |


## Examples
```yaml
# Everyone gets three diamonds on top of whatever the dungeon table rolled.
Skills:
- addlootitem{item=DIAMOND*3} ~onLootChestRoll{table=chests/simple_dungeon}
```

```yaml
Skills:
- message{m="<gold>You found fresh loot!"} @self ~onLootChestRoll
```


## See Also
- [`marklootchest`](Skills-Mechanics-marklootchest): marks the container.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate): the same kind of editing for naturally generated loot.
