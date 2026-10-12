## Description

Fires before an entity is dyed: sheep wool, wolf collars and cat collars. Uses [`EntityDyeEvent`](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/entity/EntityDyeEvent.html).

Available on **Paper only**. The dyeing player is the caster when present; otherwise the dyed entity is the caster. The dyed entity is the trigger entity and entity target.

Uses Paper's current broader entity-dye event, including collars, instead of the older sheep-only event.

## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Dyed entity type names, such as `SHEEP`, `WOLF` or `CAT`; comma separated. | any |
| color | Proposed DyeColor names, such as `RED` or `BLUE`; comma separated. | any |
| player | Whether a player is available as the actor. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this wool or collar dye change and consumption of the dye for that native dye action.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-color` | Proposed DyeColor name. |
| `event-actor / event-actor-uuid / event-actor-object` | Actor type, UUID and entity object, when available. |
| `event-player / event-player-uuid` | Dyeing player's name and UUID, when available. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onEntityDye{entity=WOLF,CAT;color=RED;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
