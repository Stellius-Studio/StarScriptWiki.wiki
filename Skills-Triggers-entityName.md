## Description

Fires before a player names a living entity, such as with a name tag. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the entity being named.

Cancelling prevents this naming action. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

Text filters examine the proposed name after formatting has been removed.

See the [PlayerNameEntityEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerNameEntityEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated entity types, such as `WOLF,CAT`. | any |
| persistent | Whether the naming action would make the entity persistent; `true` or `false`. | any |
| startswith | Case-sensitive prefix of the proposed plain-text name. | any |
| contains | Case-sensitive text contained in the proposed plain-text name. | any |
| matches | Regular expression matching the entire proposed plain-text name. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-entity` | Entity type being named. |
| `event-name` | Proposed name as plain text; empty when the event name is absent. |
| `event-persistent` | Whether the naming action would make the entity persistent. |

## Examples

```yaml
Skills:
- message{m="<yellow>That name is reserved."} @self ~onEntityName{startswith=Admin;cancel=true}
```

## See Also

- [interactEntity](Skills-Triggers-interactEntity)
