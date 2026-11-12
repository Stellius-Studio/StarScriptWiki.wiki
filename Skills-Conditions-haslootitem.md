## Description
True if the pending loot/drop list of a script bound to
[`~onLootGenerate`](Skills-Triggers-lootGenerate),
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate), or
[`~onBlockDropItem`](Skills-Triggers-blockDropItem) currently contains an item matching `item=`,
the same live list [`addlootitem`](Skills-Mechanics-addlootitem)/
[`removelootitem`](Skills-Mechanics-removelootitem)/etc. read and edit.

False (never an error) on any other trigger, since there's simply no pending list to check.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| item      | Item token to match, same grammar as [`addlootitem`](Skills-Mechanics-addlootitem)'s `item=`., i, material, mat, m, type, t | (required) |


## Examples
```yaml
# Only top up gunpowder if vanilla didn't already roll any.
Skills:
- addlootitem{item=GUNPOWDER;amount=2} ~onLootGenerate{source=minecraft:entities/creeper} -haslootitem{item=GUNPOWDER}
```


## See Also
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems): edit the pending list this condition checks.
- [`islootgeneratetable`](Skills-Conditions-islootgeneratetable): check the current table name instead of the item list.
