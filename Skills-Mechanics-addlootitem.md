## Description

`addloot` (also available as `addlootitem`) adds an item or rolls a loot table into pending
loot. It also populates a targeted container directly, placing stacks in random empty slots.

```yaml
DungeonLoot:
  Skills:
  - addloot{table=mythic:DungeonRewards} ~onLootTableGenerate{source=minecraft:chests/simple_dungeon;override=true}
```

This replaces the dungeon table's generated items with `DungeonRewards`. Define that table
in MythicMobs, then reload MythicMobs before reloading StarScript.

## Config

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `item` | i, material, mat, m, type, t | Vanilla or custom item token, such as `DIAMOND`, `MythicItem:legendary_sword`, `Crucible:...`, `Nexo:...` or `ItemsAdder:...`. Supports `*N` and placeholders. Supply either `item` or `table`. | none |
| `amount` | | Explicit item amount, overriding the item's native count and `*N`. Supports placeholders. Applies only to `item`. | native item count multiplied by `*N`, normally 1 |
| `table` | `loottable`, `droptable` | Mythic drop-table ID, explicit `mythic:ID`, or vanilla/datapack key such as `minecraft:chests/simple_dungeon`. Supports placeholders. A registered Mythic ID takes precedence when supplied without a prefix. | none |
| `random` | | Scatter stacks into random empty slots when directly targeting a container. `false` uses normal inventory insertion. Event-generated container loot always uses Paper's own scattering. | `true` |

## Random container slots

```yaml
PopulateChest:
  Skills:
  - addloot{table=mythic:DungeonRewards;random=true} @targetLocation
```

Target a chest, barrel or another container block with a location targeter. Existing items
are preserved. Stacks respect item and inventory stack limits. If the inventory fills,
compatible stacks are topped up and remaining overflow drops at the container.

When a pending loot list exists, the mechanic edits that list instead of writing directly
to the container. Paper then splits and scatters the completed loot across available slots
using its native loot-fill behavior. Random slots do not randomize the choice of loot;
MythicMobs controls its table's selection and amounts.

## MythicMobs drop tables

StarScript calls MythicMobs' native table generation. This preserves weights/chances,
`TotalItems`, `MinItems`/`MaxItems`, nested tables, table and entry conditions, rolled amounts,
custom items, stat bonuses and placeholders. The current caster, trigger and skill context
are passed to the drop metadata. Entity-death loot uses the dead entity as the dropper.
MythicMobs' normal edition requirements still apply, including Premium-only numeric expressions.

Item rewards enter the pending list or container. Registered addon item drops are unwrapped
through Mythic's drop API. Non-item rewards run through their corresponding native interfaces:
commands execute, location drops run at the loot location, and intangible rewards go to the
triggering player (or player caster). Reward messages are sent to that player when provided.
Player-only rewards require a player context; an automated generation without one logs a
warning for those entries. Non-item rewards execute immediately and cannot later be undone
by `clearlootitems` or removal of an item from the pending list.

Installed addons must register compatible Mythic drop implementations. API support does not
mean every third-party addon has been tested. `rolllootable` and marked loot chests still
collect item rewards only; this full reward delivery applies to `addloot`/`addlootitem`.

Example MythicMobs file, `plugins/MythicMobs/droptables/dungeon.yml`:

```yaml
DungeonRewards:
  TotalItems: 2
  Drops:
  - diamond 1-3 1
  - gold_ingot 2-6 3
```

## Pending loot triggers

Supported contexts are [~onLootTableGenerate](Skills-Triggers-lootTableGenerate), the existing
[~onLootGenerate](Skills-Triggers-lootGenerate), [~onEntityLootGenerate](Skills-Triggers-entityLootGenerate)
and [~onBlockDropItem](Skills-Triggers-blockDropItem). Keep loot edits synchronous with no delay:
the inventory/drop list is consumed after the event finishes.

```yaml
ExtraDungeonLoot:
  Skills:
  - addlootitem{item=DIAMOND*3} ~onLootGenerate{source=minecraft:chests/simple_dungeon}
```

With no pending list and no container target, the mechanic has nothing to populate.
Block-drop additions still need an existing item entity as their spawn anchor; clearing all
block drops first removes that anchor.

## See Also

- [~onLootTableGenerate](Skills-Triggers-lootTableGenerate): source filtering and full replacement.
- [removelootitem](Skills-Mechanics-removelootitem), [clearlootitems](Skills-Mechanics-clearlootitems), [getlootitems](Skills-Mechanics-getlootitems).
- [haslootitem](Skills-Conditions-haslootitem).
