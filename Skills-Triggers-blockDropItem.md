## Description
Fires after a block is broken and its drops have been computed (`BlockDropItemEvent`). The target
location is the broken block.

This is the real interception point for editing ordinary block-break drops.
[`~onLootGenerate`](Skills-Triggers-lootGenerate) never fires for them (confirmed from real Paper
source: `Block.dropResources` never calls `LootTable.fill(...)`), and
[`~onBlockBreak`](Skills-Triggers-blockBreak) fires too early, before any drops exist at all.
`event-block-drops` exposes the event's own live, mutable list; pair this trigger with
[`addlootitem`](Skills-Mechanics-addlootitem)/[`removelootitem`](Skills-Mechanics-removelootitem)/
[`clearlootitems`](Skills-Mechanics-clearlootitems)/[`getlootitems`](Skills-Mechanics-getlootitems)
to actually edit what drops, the same mechanics [`~onLootGenerate`](Skills-Triggers-lootGenerate)
uses, transparently supporting both list shapes.

Unlike `~onLootGenerate`'s list (plain `ItemStack`s not yet in the world), this list holds real
already-spawned dropped-item **entities**, so `addlootitem` here spawns a genuine item entity
anchored to an existing drop's location (a block that dropped nothing at all has no anchor, so
`addlootitem` silently no-ops in that specific case), and `removelootitem`/`clearlootitems`
despawn the entities they remove, not just untrack them.


## Config
| Attribute | Description                                      | Default |
|-----------|------------------------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the broken block | any     |


## Skill Variables
| Variable            | Description                    |
|-----------------------|--------------------------------------|
| `event-block`          | The broken block's material name        |
| `event-block-drops`    | The live, mutable dropped-item entity list, edited via the `*lootitem(s)` mechanics |


## Examples
```yaml
Skills:
- message{m="<green>Block drop!"} @self ~onBlockDropItem{block=STONE}
```

```yaml
# Double a specific ore's drop.
Skills:
- addlootitem{item=DIAMOND} ~onBlockDropItem{block=DIAMOND_ORE}
```

```yaml
# Strip out one particular drop, keep everything else the block would have dropped.
Skills:
- removelootitem{item=FLINT} ~onBlockDropItem{block=GRAVEL}
```

```yaml
# Fortune-scaled stone drops. hasEnchant is MythicMobs' own built-in condition, checked
# against the breaking player's equipped tool. Fixed per-level amounts, not vanilla's real
# random curve - substitute your own random-roll syntax if you have one.
FortuneStone:
  Skills:
  - removelootitem{item=COBBLESTONE} @trigger ~onBlockDropItem{block=STONE} ?hasEnchant{type=FORTUNE;level=>=1}
  - addlootitem{item=COBBLESTONE;amount=2} @trigger ~onBlockDropItem{block=STONE} ?hasEnchant{type=FORTUNE;level=1}
  - addlootitem{item=COBBLESTONE;amount=3} @trigger ~onBlockDropItem{block=STONE} ?hasEnchant{type=FORTUNE;level=2}
  - addlootitem{item=COBBLESTONE;amount=4} @trigger ~onBlockDropItem{block=STONE} ?hasEnchant{type=FORTUNE;level=3}
```


## See Also
- [`~onBlockBreak`](Skills-Triggers-blockBreak): fires earlier, before any drops exist; use [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak)/[`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) there to prevent the break or suppress drops entirely.
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems): edit the pending drop list this trigger exposes.
- [`haslootitem`](Skills-Conditions-haslootitem): check the pending drop list without editing it.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate): the block/container-loot-table and entity-death-drops counterparts.

