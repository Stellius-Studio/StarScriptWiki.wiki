## Description

Fires when a piglin finishes examining barter payment, before it throws the barter rewards. Native source: [`PiglinBarterEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/PiglinBarterEvent.html).

Available on **Paper and Spigot**. The piglin is the caster, trigger entity and entity target. This event does not identify the player who supplied payment.

Outcome data describes proposed rewards even when cancellation prevents them from being thrown. Later listeners may still change the native reward list.

## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Piglin entity type filter. | any |
| input / inputItem | Payment material names, comma separated; normally `GOLD_INGOT`. | any |
| item / outcome | Match if at least one proposed reward has one of these material names. Selects the entire barter. | any |
| cancel | Cancel the native event immediately after these trigger filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this barter's reward delivery. The payment has already been removed from the piglin's offhand before this event; cancelling does not refund the gold to either the player or the piglin.

`cancel=true` applies immediately after the trigger filters match, before skill
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill
that runs during the event (`sync=true`, `delay=0`). A delayed skill cannot veto
a completed action.

## Skill Variables

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Piglin type, UUID and entity object. |
| `event-input / event-input-amount / event-input-object` | Payment material, stack amount and independent ItemStack snapshot. |
| `event-outcome` | Comma-separated proposed reward material names in list order. |
| `event-outcome-stacks` | Number of proposed reward stacks. |
| `event-outcome-amount` | Total proposed item amount across reward stacks. |
| `event-outcome-items` | Snapshot list of proposed reward ItemStacks. Editing these snapshots does not change native rewards. |

## Examples

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onPiglinBarter{outcome=ENDER_PEARL;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)

