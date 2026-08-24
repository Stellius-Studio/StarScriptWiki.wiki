## Description
Adds an item to the pending loot/drop list of a script bound to
[`~onLootGenerate`](Skills-Triggers-lootGenerate),
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate), or
[`~onBlockDropItem`](Skills-Triggers-blockDropItem), so it's included in whatever actually
generates/drops.

Only meaningful on one of those three triggers — anywhere else there is no pending list to edit,
and the mechanic reports `CONDITION_FAILED`. On `~onBlockDropItem` specifically, the new item is
spawned as a real dropped-item entity anchored to an existing drop's location — a block that
dropped nothing at all has no anchor, so this silently no-ops there.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| item      | Item to add — vanilla material or a prefixed custom-item token (`Nexo:`/`Crucible:`/`ItemsAdder:`/`MythicItem:`), same grammar used across `addvillagertrade`/`removelootitem`/etc. | (required) |
| amount    | Stack size to add. | `1` |


## Examples
```yaml
Skills:
- addlootitem{item=DIAMOND;amount=2} ~onLootGenerate{source=minecraft:chests/simple_dungeon}
```

```yaml
Skills:
- addlootitem{item=MythicItem:legendary_sword} ~onLootGenerate{source=minecraft:chests/end_city_treasure}
```


## See Also
- [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems) — the other loot-list mechanics.
- [`haslootitem`](Skills-Conditions-haslootitem) — check the pending list without editing it.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) / [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — the triggers this mechanic works on.
- [`rolllootable`](Skills-Mechanics-rolllootable) — roll a loot table on demand, independent of a trigger.
