## Description

Fires before an entity is replaced by one or more other entities, including curing and other mob conversions. Uses [`EntityTransformEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityTransformEvent.html).

Available on **Paper and Spigot**. The original entity is the caster and trigger entity. Entity targets include the original entity and proposed replacement entities.



## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Original entity type names, comma separated. | any |
| reason | Transformation reason names, such as `CURED`, `DROWNED`, `FROZEN` or `SHEARED`; comma separated. | any |
| into / result | Match if at least one proposed replacement has one of these entity types. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this entity replacement. For death-linked transformations such as slime splitting or villager infection, this does not undo the original entity's death. Proposed replacement entities are not guaranteed to remain valid or be added to the world.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-reason` | Transformation reason name. |
| `event-count` | Number of proposed replacements. |
| `event-transformed-entities` | Snapshot list of proposed replacement entity objects. |
| `event-transformed-types` | Comma-separated proposed replacement type names. |
| `event-player / event-player-uuid` | Affected player's name and UUID, when the affected entity is a player. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onEntityTransform{entity=ZOMBIE;reason=DROWNED;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
