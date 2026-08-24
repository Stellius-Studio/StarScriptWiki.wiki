## Description
Rolls a named loot table right now, and either gives the result to the caster's inventory or
writes a comma-joined material summary into a skill variable.

`table=` is resolved **vanilla-first, MythicMobs-fallback**: a real Bukkit/datapack loot table
(e.g. `minecraft:chests/simple_dungeon`) is tried first; if no vanilla/datapack table matches
that name, a MythicMobs `DropTables:` entry of the same name is tried next, rolled via
MythicMobs' own real drop-table system. There's no prefix to force one or the other — whichever
actually resolves first wins, so avoid giving a vanilla table and a MythicMobs drop table the
exact same name.

Unlike everything else on this page, this is independent of the
[`~onLootGenerate`](Skills-Triggers-lootGenerate) trigger entirely — it's a standalone,
on-demand roll usable from any script, e.g. a custom "loot crate" or NPC reward skill.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| table     | The table's name — a namespaced key like `chests/simple_dungeon`/`minecraft:chests/simple_dungeon` for vanilla, or a bare MythicMobs drop-table id (e.g. `MyCustomTable`) if no vanilla table by that name exists. | (required) |
| luck      | Luck value applied to the roll (vanilla tables only — matches the vanilla luck stat used for fishing/looting bonuses; MythicMobs drop tables don't take a luck parameter). | `0` |
| give      | `true` adds the rolled items to the caster's inventory, dropping any overflow at their feet. `false` only fills `var=`, giving nothing. | `true` |
| var       | Skill-variable name for a comma-joined material-name summary of the rolled items. | (none) |


## Examples
```yaml
Skills:
- rolllootable{table=chests/simple_dungeon} @self ~onInteract
```

```yaml
# A MythicMobs DropTables: entry, since no vanilla table named this exists.
Skills:
- rolllootable{table=BossRewardTable} @self ~onInteract
```

```yaml
# Preview without giving.
Skills:
- rolllootable{table=chests/shipwreck_treasure;give=false;var=preview}
- msg{msg="This crate would give: <skill.var.preview-names>"}
```


## See Also
- [`marklootchest`](Skills-Mechanics-marklootchest) — roll a table into a container automatically on first open, instead of from a skill line.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) / [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems) — edit loot as it naturally generates, rather than rolling on demand.
- [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) — edit non-MythicMobs entity death drops the same way.
