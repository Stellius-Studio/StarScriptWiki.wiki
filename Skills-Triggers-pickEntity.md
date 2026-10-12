## Description

Fires when a player uses pick entity, usually middle click, on an entity that supplies an eligible item. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the entity being picked.

Cancelling prevents this pick operation from selecting a hotbar slot, moving an existing item to the hotbar, or creating the picked item in creative mode. The entity itself is unchanged. An allowed attempt may still do nothing if the item is absent from a survival player's inventory. This is separate from picking up a dropped item or interacting with an entity.

Set `cancel=true` on the trigger token to veto the native action when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed action.

See the [PlayerPickEntityEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerPickEntityEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated entity types, such as `ARMOR_STAND,ITEM_FRAME`. | any |
| includeData | Whether the request asks to include entity data; `true` or `false`. Game mode still controls the resulting item. | any |
| sourceSlot | Comma-separated source inventory slots, `0`–`35`; `-1` means the item is absent. | any |
| targetSlot | Comma-separated proposed hotbar slots, `0`–`8`. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Comma-separated value filters ignore case. Slot numbers are zero based. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-player` / `event-player-uuid` | Player name and UUID. |
| `event-entity` / `event-entity-uuid` / `event-entity-object` | Picked entity type, UUID and native object. |
| `event-include-data` | Whether the request asks to include entity data. |
| `event-source-slot` | Source inventory slot, or `-1` when absent. |
| `event-target-slot` | Proposed hotbar slot, `0`–`8`. |

## Examples

```yaml
Skills:
- message{m="<yellow>Picking display entities is disabled."} @self ~onPickEntity{entity=ARMOR_STAND;cancel=true}
```

## See Also

- [pickBlock](Skills-Triggers-pickBlock)
- [itemHeld](Skills-Triggers-itemHeld)
