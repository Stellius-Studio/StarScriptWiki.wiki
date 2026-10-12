## Description

Fires before a player stops using an entity's spectator camera and returns to their own camera. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the entity whose camera they are leaving.

Cancelling retains the previous camera and prevents this camera change's teleport and camera packet. Switching directly to a different entity's camera uses [spectateStart](Skills-Triggers-spectateStart) instead. This event can also be raised by server actions that reset the camera; it is not limited to a particular key press.

Set `cancel=true` on the trigger token to veto the native action when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed camera change.

See the [PlayerStopSpectatingEntityEvent API](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/player/PlayerStopSpectatingEntityEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated types of the camera entity being left. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Comma-separated filters ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-player` / `event-player-uuid` | Player name and UUID. |
| `event-entity` / `event-entity-uuid` / `event-entity-object` | Camera entity being left: type, UUID and native object. |

## Examples

```yaml
Skills:
- message{m="<yellow>Please finish watching this scene."} @self ~onSpectateStop{entity=ARMOR_STAND;cancel=true}
```

## See Also

- [spectateStart](Skills-Triggers-spectateStart)
- [gamemodeChange](Skills-Triggers-gamemodeChange)
