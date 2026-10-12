## Description

Fires before a human entity receives gameplay exhaustion from actions such as sprinting, swimming, jumping, mining, combat or regeneration. Uses [`EntityExhaustionEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityExhaustionEvent.html).

Available on **Paper and Spigot**. The affected human entity is the caster, trigger entity and entity target.

Enchantment-caused `ENCHANTMENT_EFFECT` exhaustion is excluded from this trigger, even when explicitly filtered. Movement reasons can fire frequently.

## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Affected entity type names, comma separated. | any |
| reason | Exhaustion reason names, such as `SPRINT`, `SWIM`, `JUMP`, `BLOCK_MINED`, `ATTACK`, `DAMAGED` or `REGEN`; comma separated. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this exhaustion amount from being added. The movement, mining, damage, attack or healing that caused it is already a separate action.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-amount` | Exhaustion amount that would be added. |
| `event-reason` | Exhaustion reason name. |
| `event-player / event-player-uuid` | Affected player's name and UUID, when the affected entity is a player. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onExhaustion{reason=SPRINT,JUMP_SPRINT;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
