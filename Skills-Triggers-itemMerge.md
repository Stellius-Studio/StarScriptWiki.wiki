## Description

Fires before one dropped item entity transfers items into another nearby item entity. Native source: [`ItemMergeEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/ItemMergeEvent.html).

Available on **Paper and Spigot**. The source item entity is the caster and trigger entity. Both source and destination item entities are entity targets.

A merge can be partial when the destination reaches its maximum stack size. ItemStack variables are independent snapshots and do not change the native stacks when edited.

## Config

| Attribute | Description | Default |
|---|---|---|
| item | Source item material names, comma separated. | any |
| targetItem | Destination item material names, comma separated. | any |
| cancel | Cancel the native event immediately after these trigger filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this stack transfer and any item-entity removal caused by it. It does not cancel item pickup or block subsequent merge attempts.

`cancel=true` applies immediately after the trigger filters match, before skill
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill
that runs during the event (`sync=true`, `delay=0`). A delayed skill cannot veto
a completed action.

## Skill Variables

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Source item entity type, UUID and object. |
| `event-item / event-item-amount / event-item-object` | Source material, amount and independent ItemStack snapshot. |
| `event-target-item / event-target-amount / event-target-item-object` | Destination material, amount and independent ItemStack snapshot. |
| `event-target-uuid / event-target-object` | Destination item entity UUID and object. |
| `event-combined-amount` | Total number of items in both stacks before the merge. This is not a guaranteed final stack size. |

## Examples

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onItemMerge{item=DIAMOND;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)

