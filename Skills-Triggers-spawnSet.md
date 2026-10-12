## Description

Fires before a player's personal respawn point is set or removed. Requires **Paper**. The player is the caster and trigger entity; when setting a point, that location is available to location targeters.

Cancelling prevents this change to the personal respawn point. It does not cancel a separate bed-entry action or a respawn already in progress. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

Use `cause=BED,RESPAWN_ANCHOR` for player interactions. Commands, plugins and respawn processing can also cause this event.

See the [PlayerSetSpawnEvent API](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/player/PlayerSetSpawnEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| cause | Comma-separated causes: `BED`, `RESPAWN_ANCHOR`, `PLAYER_RESPAWN`, `COMMAND`, `PLUGIN`, `UNKNOWN`. | any |
| world | Comma-separated destination world names. A removal has no destination and cannot match a named world. | any |
| forced | Whether the proposed point is forced; `true` or `false`. | any |
| removing | Whether the point is being removed; `true` or `false`. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-cause` | Cause of the proposed change. |
| `event-forced` | Whether the proposed spawn point is forced. |
| `event-removing` | `true` when the personal point is being removed. |
| `event-spawn-world` | Destination world name; only present when setting a point. |
| `event-spawn-x` | Proposed X coordinate; only present when setting a point. |
| `event-spawn-y` | Proposed Y coordinate; only present when setting a point. |
| `event-spawn-z` | Proposed Z coordinate; only present when setting a point. |
| `event-spawn-yaw` | Proposed spawn angle; only present when setting a point. |

## Examples

```yaml
Skills:
- message{m="<yellow>Beds cannot set your spawn in this world."} @self ~onSpawnSet{cause=BED;world=arena;cancel=true}
```

## See Also

- [bedEnter](Skills-Triggers-bedEnter)
- [respawn](Skills-Triggers-respawn)
