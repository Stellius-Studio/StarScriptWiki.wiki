## Description

`~onLootTableGenerate` exposes the same container loot event as
[~onLootGenerate](Skills-Triggers-lootGenerate). Both names support `source` and `override`.

```yaml
DungeonLoot:
  Skills:
  - addloot{table=mythic:DungeonRewards} ~onLootTableGenerate{source=minecraft:chests/simple_dungeon;override=true}
```

`override=true` removes the event's original generated loot before the first matching,
usable override binding executes. Additional override bindings for that same event keep
earlier replacement items. A failed script usability/condition check does not clear loot.
Later bindings or other plugins can still modify the event's list.

This replaces each matching generation, not the stored loot-table definition or the contents
of already-generated chests. `source` matches the complete namespaced table key.

Keep these bindings synchronous with no delay. Do not use `cancel=true` for replacement:
cancelling prevents Paper from filling the container at all. Paper scatters the resulting
items into available container slots after the event returns.

| Attribute | Description | Default |
|-----------|-------------|---------|
| `source` | Exact namespaced generating table key, such as `minecraft:chests/simple_dungeon`. | any table |
| `override` | Clear generated loot once for this event before a matching usable override binding executes. | `false` |

See [~onLootGenerate](Skills-Triggers-lootGenerate) for event variables and limitations,
and [addloot](Skills-Mechanics-addloot) for MythicMobs tables and random container population.
