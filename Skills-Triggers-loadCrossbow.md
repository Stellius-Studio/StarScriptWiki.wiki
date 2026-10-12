## Description

Fires before a living entity loads a projectile into a crossbow. Uses [`EntityLoadCrossbowEvent`](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/entity/EntityLoadCrossbowEvent.html).

Available on **Paper only**. The entity loading the crossbow is the caster, trigger entity and entity target.



## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Loading entity type names, comma separated. | any |
| item | Crossbow item material filter. | any |
| hand | `HAND` or `OFF_HAND`; comma separated. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents the crossbow from loading. The projectile that would have been loaded is not consumed.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-item` | Crossbow material. |
| `event-item-object` | Crossbow ItemStack. |
| `event-hand` | Equipment slot name. |
| `event-consume-item` | Whether the projectile would be consumed if loading completes. |
| `event-player / event-player-uuid` | Affected player's name and UUID, when the affected entity is a player. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onLoadCrossbow{entity=PLAYER;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
