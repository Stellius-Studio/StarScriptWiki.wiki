## Description

Fires before a player adds an item to a frame, rotates its item, or removes its item by hitting the frame. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the item frame.

Cancelling prevents this item change. For `PLACE`, the held item is retained; for `ROTATE`, the rotation is retained; for `REMOVE`, the framed item is retained. This does not cancel the earlier interaction or damage event, and does not protect the empty frame from destruction. Set `cancel=true` on the trigger token to veto the native action when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed action.

See the [PlayerItemFrameChangeEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerItemFrameChangeEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| action | Comma-separated actions: `PLACE`, `ROTATE`, `REMOVE`. | any |
| entity | Frame types: `ITEM_FRAME`, `GLOW_ITEM_FRAME`. | any |
| item | Comma-separated material names of the item involved in this change. | any |
| rotation | Current frame rotation, such as `NONE` or `CLOCKWISE_45`. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Comma-separated filters ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-player` / `event-player-uuid` | Player name and UUID. |
| `event-entity` / `event-entity-uuid` / `event-entity-object` | Frame type, UUID and native frame object. |
| `event-action` | `PLACE`, `ROTATE` or `REMOVE`. |
| `event-item` / `event-item-object` | Material and item snapshot involved in the change. |
| `event-rotation` | Frame rotation before this change. |

## Examples

```yaml
Skills:
- message{m="<yellow>This map is locked in place."} @self ~onItemFrameChange{action=ROTATE,REMOVE;item=FILLED_MAP;cancel=true}
```

## See Also

- [interactEntity](Skills-Triggers-interactEntity)
- [armorStandManipulate](Skills-Triggers-armorStandManipulate)
