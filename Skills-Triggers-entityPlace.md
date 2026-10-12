## Description

Fires before an item placement adds an armor stand, boat, minecart or end crystal to the world. Works on **Paper and Spigot**. With a player, the player is the caster and trigger entity; `@targeted` is the proposed entity. Without a player, the skill uses the clicked block location as its origin and the proposed entity as its trigger entity and target.

Cancelling prevents the entity from being added and prevents the placement item from being consumed. This does not cover every entity spawn: spawn eggs and ordinary creature spawning use other events. The native entity object exists during this event but has not yet been added to the world, and remains unspawned if cancelled. Delayed skills must not assume it is still usable.

Set `cancel=true` on the trigger token to veto the native placement when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed placement.

See the [EntityPlaceEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityPlaceEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated types of the entity being placed. | any |
| block / blocks / b | Shared block matcher for the clicked block. | any |
| face | Comma-separated clicked block faces, such as `UP`. | any |
| hand | Player hands: `HAND`, `OFF_HAND`. | any |
| player | Whether a player is present; `true` or `false`. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Comma-separated value filters ignore case. Block filters use the shared block matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-entity` / `event-entity-uuid` / `event-entity-object` | Proposed entity type, UUID and native object. |
| `event-player-present` | Whether a player is present. |
| `event-player` / `event-player-uuid` | Player name and UUID; present only with a player. |
| `event-block` / `event-block-object` | Clicked block material and native object. |
| `event-face` | Clicked block face. |
| `event-hand` | Hand used for the placement. |

## Examples

```yaml
Skills:
- message{m="<yellow>Armor stands cannot be placed here."} @self ~onEntityPlace{entity=ARMOR_STAND;player=true;cancel=true}
```

## See Also

- [entitySpawn](Skills-Triggers-entitySpawn)
- [armorStandManipulate](Skills-Triggers-armorStandManipulate)
