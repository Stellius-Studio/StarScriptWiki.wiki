## Description
Reads the pending loot list of an [`~onLootGenerate`](Skills-Triggers-lootGenerate)-bound script
into skill variables, so a script can inspect what vanilla was about to generate before deciding
what to add or remove.

Only meaningful on a script bound to `~onLootGenerate` — anywhere else there is no pending loot
list to read, and the mechanic reports `CONDITION_FAILED`.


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
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the trigger this mechanic requires.
