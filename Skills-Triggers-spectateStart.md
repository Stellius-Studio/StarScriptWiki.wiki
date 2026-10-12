## Description

Fires before a spectator starts viewing through an entity or changes to another entity's camera. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the proposed camera entity.

Cancelling keeps the previous camera and prevents the camera change's teleport and camera packet. When switching directly between entities, this start event fires without a separate stop event. The previous target is the player themselves when they were using their own camera.

Set `cancel=true` on the trigger token to veto the native action when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed camera change.

See the [PlayerStartSpectatingEntityEvent API](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/player/PlayerStartSpectatingEntityEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated proposed camera entity types. | any |
| from | Comma-separated previous camera entity types; `PLAYER` also matches the player's own camera. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Comma-separated filters ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-player` / `event-player-uuid` | Spectator name and UUID. |
| `event-entity` / `event-entity-uuid` / `event-entity-object` | Proposed camera entity type, UUID and native object. |
| `event-previous-target` / `event-previous-target-uuid` / `event-previous-target-object` | Previous camera entity, or the player themselves. |

## Examples

```yaml
Skills:
- message{m="<yellow>That camera is unavailable."} @self ~onSpectateStart{entity=ARMOR_STAND;cancel=true}
```

## See Also

- [spectateStop](Skills-Triggers-spectateStop)
- [gamemodeChange](Skills-Triggers-gamemodeChange)
