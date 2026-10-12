## Description

Fires before an area-effect cloud applies its effects to nearby living entities. Native clouds attempt application every five ticks after their initial wait time. Native source: [`AreaEffectCloudApplyEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/AreaEffectCloudApplyEvent.html).

Available on **Paper and Spigot**. The cloud's source entity is the caster when available; otherwise the cloud is the caster. The cloud is the trigger entity, and the proposed affected entities are the entity targets.

A proposed victim is not guaranteed to receive effects: the cloud may be exhausted partway through the batch. Cancelling with an `affected` filter cancels the entire batch.

## Config

| Attribute | Description | Default |
|---|---|---|
| source | Source entity type names, comma separated. Missing or non-entity sources do not match. | any |
| affected | Match if at least one proposed victim has one of these entity types. Selects the whole application batch. | any |
| cancel | Cancel the native event immediately after these trigger filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this cloud application batch, including the corresponding victim tracking and changes to cloud radius/duration on use. It does not remove the cloud or cancel its ordinary age and radius updates; the cloud can try again later.

`cancel=true` applies immediately after the trigger filters match, before skill
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill
that runs during the event (`sync=true`, `delay=0`). A delayed skill cannot veto
a completed action.

## Skill Variables

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Area-effect cloud type, UUID and entity object. |
| `event-source / event-source-uuid / event-source-object` | Source entity type, UUID and object, when available. |
| `event-affected-count / event-affected-entities` | Proposed victim count and snapshot list of entity objects. |
| `event-radius` | Cloud radius in blocks before application. |
| `event-duration` | Cloud duration in ticks before application. |
| `event-reapplication-delay` | Ticks before a successfully affected entity can be affected again. |

## Examples

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onAreaEffectApply{affected=VILLAGER;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)

