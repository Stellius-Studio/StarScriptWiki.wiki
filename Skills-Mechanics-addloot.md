## Description

`addloot` is an alias of [addlootitem](Skills-Mechanics-addlootitem). It supports single items,
full MythicMobs drop tables, pending event loot and random placement in targeted containers.

```yaml
DungeonLoot:
  Skills:
  - addloot{table=mythic:DungeonRewards} ~onLootTableGenerate{source=minecraft:chests/simple_dungeon;override=true}
```

See [addlootitem](Skills-Mechanics-addlootitem) for configuration and examples.
