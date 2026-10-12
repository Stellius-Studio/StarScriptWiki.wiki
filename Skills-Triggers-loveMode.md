## Description

Fires before an animal enters love mode after being fed breeding food. Uses [`EntityEnterLoveModeEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityEnterLoveModeEvent.html).

Available on **Paper and Spigot**. The feeder is the caster when available; otherwise the animal is the caster. The animal is the trigger entity and entity target.



## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Animal type names, comma separated. | any |
| player | Match whether a player caused love mode. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| restore | Refund one captured feeding item after a final veto, when the original hand slot and item data still match. See [state restoration](Skills-Triggers-Restoration). | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents the animal from entering love mode. The feeding item is still consumed by the native event; cancellation does not refund it.

`restore=true` opts in to a guarded feeding-item refund on the next tick. It requires the native player interaction precursor and skips creative feeding, item replacements, items with a use-remainder, missing captures and subsequent inventory changes. Other plugin effects and advancement progress are not rolled back.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Affected entity type, UUID and object. |
| `event-ticks` | Proposed love-mode duration in ticks. |
| `event-actor / event-actor-uuid / event-actor-object` | Feeder type, UUID and entity object, when a feeder exists. |
| `event-player / event-player-uuid` | Feeding player's name and UUID, when the feeder is a player. |
| `event-restore-supported / event-restore-captured` | Restoration-plan support and capture availability when `restore=true`; final guards still run next tick. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onLoveMode{entity=COW;cancel=true}
```

Cancel breeding and refund the captured feeding item:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onLoveMode{entity=COW;cancel=true;restore=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
