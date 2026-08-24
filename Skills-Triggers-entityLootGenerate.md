## Description
Fires when a non-MythicMobs entity dies, right before its vanilla loot drops, exposing the same
live-editable loot list [`~onLootGenerate`](Skills-Triggers-lootGenerate) exposes for
block/container loot — this is the entity-death-drops counterpart, backed by
`EntityDeathEvent#getDrops()` instead of `LootGenerateEvent`.

**MythicMobs-tracked mobs are always skipped** — MythicMobs already owns loot for its own mobs
via its own drop-table system, so this trigger only ever fires for plain vanilla mobs (or mobs
from other plugins MythicMobs has no opinion on). Player deaths are also excluded (that's
[`~onDeath`](Skills-Triggers-death)).

Reuses the exact same [`addlootitem`](Skills-Mechanics-addlootitem)/
[`removelootitem`](Skills-Mechanics-removelootitem)/[`clearlootitems`](Skills-Mechanics-clearlootitems)/
[`getlootitems`](Skills-Mechanics-getlootitems) mechanics as `~onLootGenerate` — no separate
entity-specific mechanics exist, since the same `event-loot-object` live-list convention covers
both.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| entity    | Only fire for this entity type (e.g. `ZOMBIE`). | (any) |


## Skill Variables
| Variable            | Description                                                         |
|----------------------|-----------------------------------------------------------------------|
| `event-entity`       | The dying entity's type name                                          |
| `event-loot-object`  | The live, mutable pending drop list — edit via the `*lootitem(s)` mechanics |


## Examples
```yaml
Skills:
- addlootitem{item=DIAMOND} ~onEntityLootGenerate{entity=ZOMBIE}
```

```yaml
# Double every vanilla drop from skeletons, plus a bonus item.
Skills:
- getlootitems{var=loot} ~onEntityLootGenerate{entity=SKELETON}
- addlootitem{item=BONE;amount=2} ~onEntityLootGenerate{entity=SKELETON}
```


## See Also
- [`~onLootGenerate`](Skills-Triggers-lootGenerate) — the block/container counterpart to this trigger.
- [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — the ordinary block-break-drops counterpart.
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) / [`clearlootitems`](Skills-Mechanics-clearlootitems) / [`getlootitems`](Skills-Mechanics-getlootitems) — edit the pending drop list this trigger exposes.
- [`haslootitem`](Skills-Conditions-haslootitem) — check the pending drop list without editing it.
- [Triggers](Skills-Triggers) — the full trigger catalog.
