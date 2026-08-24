## Description
Adds an item to the pending loot list of an [`~onLootGenerate`](Skills-Triggers-lootGenerate)-bound
script, so it's included in whatever the chest/dispenser/fishing loot roll actually generates.

Only meaningful on a script bound to `~onLootGenerate` — anywhere else there is no pending loot
list to edit, and the mechanic reports `CONDITION_FAILED`.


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
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the trigger this mechanic requires.
- [`rolllootable`](Skills-Mechanics-rolllootable) — roll a loot table on demand, independent of a trigger.
