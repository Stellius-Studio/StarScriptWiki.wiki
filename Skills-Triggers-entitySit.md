## Description

Fires before an entity sits down or stands up, such as a pet or an animal with sitting behaviour. Uses [`EntityToggleSitEvent`](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/entity/EntityToggleSitEvent.html).

Available on **Paper only**. The affected entity is the caster, trigger entity and entity target.



## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Affected entity type names, comma separated. | any |
| sitting | `true` for sitting down; `false` for standing up. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this proposed sitting-state change.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-sitting` | Proposed sitting state. |
| `event-player / event-player-uuid` | Affected player's name and UUID, when the affected entity is a player. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onEntitySit{entity=WOLF;sitting=false;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
