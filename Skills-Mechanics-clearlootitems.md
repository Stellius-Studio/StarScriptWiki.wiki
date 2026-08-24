## Description
Wipes the entire pending loot list of an [`~onLootGenerate`](Skills-Triggers-lootGenerate)-bound
script — typically the first line of a script that replaces vanilla loot with fully custom loot
via subsequent [`addlootitem`](Skills-Mechanics-addlootitem) lines.

Only meaningful on a script bound to `~onLootGenerate` — anywhere else there is no pending loot
list to edit, and the mechanic reports `CONDITION_FAILED`.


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
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the trigger this mechanic requires.
