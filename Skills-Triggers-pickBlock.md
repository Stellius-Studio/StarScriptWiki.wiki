## Description

Fires when a player uses pick block, usually middle click, on a block that supplies an eligible item. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the block location.

Cancelling prevents this pick operation from selecting a hotbar slot, moving an existing item to the hotbar, or creating the picked item in creative mode. The block itself is unchanged. An allowed attempt may still do nothing if the item is absent from a survival player's inventory. This is separate from picking up a dropped item.

Set `cancel=true` on the trigger token to veto the native action when its filters match. The flag applies immediately, before skill conditions or a delayed skill body. A delayed skill cannot later veto the completed action.

See the [PlayerPickBlockEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerPickBlockEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | Shared block matcher for the block being picked. | any |
| includeData | Whether the request asks to include block data; `true` or `false`. Permission and game mode still control whether data is copied. | any |
| sourceSlot | Comma-separated source inventory slots, `0`–`35`; `-1` means the item is absent. | any |
| targetSlot | Comma-separated proposed hotbar slots, `0`–`8`. | any |
| cancel | Cancel the native action when these filters match. | `false` |

Slot numbers are zero based. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-player` / `event-player-uuid` | Player name and UUID. |
| `event-block` / `event-block-object` | Block material and native block object. |
| `event-block-data` | Current block data string. |
| `event-include-data` | Whether the request asks to include block data. |
| `event-source-slot` | Source inventory slot, or `-1` when absent. |
| `event-target-slot` | Proposed hotbar slot, `0`–`8`. |

## Examples

```yaml
Skills:
- message{m="<yellow>Picking this block is disabled here."} @self ~onPickBlock{block=CHEST;cancel=true}
```

## See Also

- [pickEntity](Skills-Triggers-pickEntity)
- [itemHeld](Skills-Triggers-itemHeld)
