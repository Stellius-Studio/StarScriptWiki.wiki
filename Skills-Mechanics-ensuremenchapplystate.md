## Description
Replays the `ENCHANT_APPLY` trigger, once per physical item, for every enchant in the target
player's `slot=` that declares an `~onEnchantApply` skill but has not yet had it fired for this
item.

Items that are born already-enchanted — MythicMobs drop tables and mob `Equipment:`,
MythicCrucible-built items, `/mm items give`, vanilla loot, `/give` with enchant NBT — never pass
through an enchanting table, anvil, or the `/enchant` command, so their apply-time effects (the
`Attributes:` shorthand, `itemattribute`) are never installed. MythicEnchants already runs this
automatically the first time such an item becomes live on a player (any equip / held-item change,
plus the join-time scan); use this mechanic to force it immediately after a script hands a player
a freshly-built enchanted item.

A per-item marker is set for each enchant once fired, so repeat casts (and the automatic
equip-time pass) never double-apply.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| slot      | s       | Which equipment slot to scan — `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, or `all` to scan every slot | hand |


## Examples
```yaml
Skills:
- ensuremenchapplystate{slot=head} @self
```

```yaml
# After giving a player a fully-built enchanted set, install every piece's apply-time effects now
Skills:
- ensuremenchapplystate{slot=all} @trigger ~onSkill
```


## Aliases
None.
