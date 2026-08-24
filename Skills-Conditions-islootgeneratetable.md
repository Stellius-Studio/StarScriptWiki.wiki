## Description
True if the current [`~onLootGenerate`](Skills-Triggers-lootGenerate) event's loot table matches
`table=` (compares against `event-loot-table`, the trigger's own namespaced-key variable).

False (never an error) on any other trigger. Equivalent to the trigger's own `source=` config
filter, but usable mid-script — e.g. behind a compound condition alongside other checks, rather
than only at the trigger token itself.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| table     | The loot table's namespaced key to compare against, e.g. `minecraft:chests/simple_dungeon`. | (required) |


## Examples
```yaml
Skills:
- clearlootitems ~onLootGenerate islootgeneratetable{table=minecraft:chests/end_city_treasure}
- addlootitem{item=MythicItem:legendary_sword} ~onLootGenerate islootgeneratetable{table=minecraft:chests/end_city_treasure}
```


## See Also
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the trigger this condition reads from.
- [`haslootitem`](Skills-Conditions-haslootitem) — check the pending item list instead of the table name.
