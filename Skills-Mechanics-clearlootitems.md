## Description
Wipes the entire pending loot/drop list of a script bound to
[`~onLootGenerate`](Skills-Triggers-lootGenerate),
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate), or
[`~onBlockDropItem`](Skills-Triggers-blockDropItem) — typically the first line of a script that
replaces vanilla loot with fully custom loot via subsequent
[`addlootitem`](Skills-Mechanics-addlootitem) lines.

Only meaningful on one of those three triggers — anywhere else there is no pending list to edit,
and the mechanic reports `CONDITION_FAILED`. On `~onBlockDropItem` specifically, every real
dropped-item entity is also removed from the world.


## Config
No config.


## Examples
```yaml
Skills:
- clearlootitems ~onLootGenerate{source=minecraft:chests/end_city_treasure}
- addlootitem{item=MythicItem:legendary_sword} ~onLootGenerate{source=minecraft:chests/end_city_treasure}
- addlootitem{item=GOLDEN_APPLE;amount=3} ~onLootGenerate{source=minecraft:chests/end_city_treasure}
```


## See Also
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`getlootitems`](Skills-Mechanics-getlootitems) — the other loot-list mechanics.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) / [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — the triggers this mechanic works on.
