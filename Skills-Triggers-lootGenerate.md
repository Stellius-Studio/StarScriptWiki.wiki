## Description
Fires when a loot table generates loot for a block/container — chests, dispensers, fishing, or a
plugin calling `LootTable#fillInventory(...)` directly.

**Does not fire for entity-death drops** — confirmed from real Paper source, `LootGenerateEvent`'s
own class doc says so explicitly. A mob kill's drops are a structurally different Bukkit
mechanism (`EntityDeathEvent#getDrops()` instead) — see
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) for editing those. This trigger is
about natural structure/container loot, not kills.

`event-loot-object` exposes the event's own live, mutable item list — pair this trigger with
[`addlootitem`](Skills-Mechanics-addlootitem)/[`removelootitem`](Skills-Mechanics-removelootitem)/
[`clearlootitems`](Skills-Mechanics-clearlootitems)/[`getlootitems`](Skills-Mechanics-getlootitems)
to actually edit what generates.


## Config
| Attribute | Description                                                    | Default |
|-----------|-----------------------------------------------------------------------|---------|
| source    | Only fire for this loot table's namespaced key (e.g. `minecraft:chests/simple_dungeon`) | (any) |


## Skill Variables
| Variable              | Description                                                        |
|-------------------------|----------------------------------------------------------------------------|
| `event-loot-table`      | The generating loot table's namespaced key                                 |
| `event-loot-object`     | The live, mutable pending loot list — edit via the `*lootitem(s)` mechanics |
| `event-plugin-caused`   | `true`/`false` — whether this fired from a plugin calling `fillInventory(...)` directly rather than natural generation |


## Examples
```yaml
Skills:
- addlootitem{item=DIAMOND;amount=2} ~onLootGenerate{source=minecraft:chests/simple_dungeon}
```

```yaml
# Replace vanilla loot with fully custom loot.
Skills:
- clearlootitems ~onLootGenerate{source=minecraft:chests/end_city_treasure}
- addlootitem{item=MythicItem:legendary_sword} ~onLootGenerate{source=minecraft:chests/end_city_treasure}
- addlootitem{item=GOLDEN_APPLE;amount=3} ~onLootGenerate{source=minecraft:chests/end_city_treasure}
```

```yaml
# Remove a specific vanilla item vanilla might have rolled, keep everything else.
Skills:
- removelootitem{item=SADDLE} ~onLootGenerate{source=minecraft:chests/pillager_outpost}
```


## See Also
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems) — edit the pending loot list this trigger exposes.
- [`haslootitem`](Skills-Conditions-haslootitem) / [`islootgeneratetable`](Skills-Conditions-islootgeneratetable) — check the pending list or the current table name without editing anything.
- [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) — the entity-death-drops counterpart, for non-MythicMobs mobs.
- [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — the ordinary block-break-drops counterpart (this trigger never fires for those — see its own page for why).
- [`rolllootable`](Skills-Mechanics-rolllootable) — roll a named loot table (vanilla or MythicMobs) on demand, independent of this trigger.
- [`marklootchest`](Skills-Mechanics-marklootchest) — mark a container to auto-roll a table on first open, instead of scripting a reaction to this trigger.
- [Triggers](Skills-Triggers) — the full trigger catalog.
