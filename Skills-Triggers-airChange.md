## Description

Fires before an entity's remaining air changes, including underwater breathing loss and recovery. Uses [`EntityAirChangeEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityAirChangeEvent.html).

Available on **Paper and Spigot**. The affected entity is the caster, trigger entity and entity target.

This can fire every tick while air changes. Use filters and short skills for frequent breathing updates.

## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Affected entity type names, comma separated. | any |
| decreasing | `true` for air loss; `false` for recovery or an unchanged value. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this remaining-air update. It does not separately cancel drowning damage.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-old-air` | Air remaining before the update, in ticks, for living entities; otherwise the proposed amount. |
| `event-air` | Proposed air remaining, in ticks. |
| `event-decreasing` | Whether proposed air is lower than the previous amount. |
| `event-player / event-player-uuid` | Affected player's name and UUID, when the affected entity is a player. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onAirChange{entity=PLAYER;decreasing=true;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
