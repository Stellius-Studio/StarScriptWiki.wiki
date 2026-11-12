## Description
Removes items matching `item=` from the pending loot/drop list of a script bound to
[`~onLootGenerate`](Skills-Triggers-lootGenerate),
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate), or
[`~onBlockDropItem`](Skills-Triggers-blockDropItem).

Only meaningful on one of those three triggers; anywhere else there is no pending list to edit,
and the mechanic reports `CONDITION_FAILED`. Also reports `CONDITION_FAILED` if nothing matched.
On `~onBlockDropItem` specifically, a removed match's real dropped-item entity is also removed
from the world.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| item      | Item token to match, using the same grammar as [`addlootitem`](Skills-Mechanics-addlootitem)'s `item=, matched material, custom-item-aware, ignoring amount., i, material, mat, m, type, t | (required) |
| all       | `true` removes every match; `false` removes only the first match found. | `true` |


## Examples
```yaml
Skills:
- removelootitem{item=SADDLE} ~onLootGenerate{source=minecraft:chests/pillager_outpost}
```

```yaml
# Only thin out one duplicate, keep the rest.
Skills:
- removelootitem{item=ARROW;all=false} ~onLootGenerate{source=minecraft:chests/abandoned_mineshaft}
```


## See Also
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems): the other loot-list mechanics.
- [`haslootitem`](Skills-Conditions-haslootitem): check the pending list without editing it.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) / [`~onBlockDropItem`](Skills-Triggers-blockDropItem): the triggers this mechanic works on.
