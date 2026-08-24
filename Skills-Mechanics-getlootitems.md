## Description
Reads the pending loot/drop list of a script bound to
[`~onLootGenerate`](Skills-Triggers-lootGenerate),
[`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate), or
[`~onBlockDropItem`](Skills-Triggers-blockDropItem) into skill variables, so a script can inspect
what's about to generate/drop before deciding what to add or remove.

Only meaningful on one of those three triggers — anywhere else there is no pending list to read,
and the mechanic reports `CONDITION_FAILED`.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| var       | Skill-variable name prefix. | `loot` |


## Skill Variables
| Variable          | Description                                             |
|-------------------|----------------------------------------------------------|
| `<var>-count`      | Number of non-air items currently in the pending loot list |
| `<var>-names`      | Comma-joined material names of every non-air item          |


## Examples
```yaml
Skills:
- getlootitems{var=loot}
- msg{msg="This chest is about to drop <skill.var.loot-count> item(s): <skill.var.loot-names>"} ~onLootGenerate{source=minecraft:chests/simple_dungeon}
```


## See Also
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) — the other loot-list mechanics.
- [`haslootitem`](Skills-Conditions-haslootitem) — a boolean check for a specific item, without reading the whole list.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) / [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — the triggers this mechanic works on.
