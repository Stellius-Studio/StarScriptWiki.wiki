## Description
Removes items matching `item=` from the pending loot list of an
[`~onLootGenerate`](Skills-Triggers-lootGenerate)-bound script.

Only meaningful on a script bound to `~onLootGenerate` — anywhere else there is no pending loot
list to edit, and the mechanic reports `CONDITION_FAILED`. Also reports `CONDITION_FAILED` if
nothing matched.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| item      | Item token to match — same grammar as [`addlootitem`](Skills-Mechanics-addlootitem)'s `item=`, matched material/custom-item-aware, ignoring amount. | (required) |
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
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems) — the other loot-list mechanics.
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the trigger this mechanic requires.
