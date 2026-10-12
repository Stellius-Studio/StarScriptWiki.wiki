## Description

Fires before a player swaps a held item with an equipment slot. Requires **Paper**. The player is the caster, trigger entity and default target.

Cancelling prevents this equipment swap. This hook covers the native equipment-slot swap action; ordinary inventory clicks have their own trigger. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

See the [PlayerSwapWithEquipmentSlotEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerSwapWithEquipmentSlotEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| slot | Comma-separated equipment slots, such as `HEAD`, `CHEST`, `LEGS`, `FEET`. | any |
| item | Comma-separated material names for the item in the player's hand. | any |
| equippedItem | Comma-separated material names for the item currently in the destination slot; `AIR` means empty. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-slot` | Destination equipment slot. |
| `event-item` | Material of the held item before the swap. |
| `event-equipped-item` | Material of the item currently in the destination slot. |

## Examples

```yaml
Skills:
- message{m="<yellow>Chest equipment is locked here."} @self ~onEquipSwap{slot=CHEST;cancel=true}
```

## See Also

- [swapHands](Skills-Triggers-swapHands)
- [inventoryClick](Skills-Triggers-inventoryClick)
- [armorStandManipulate](Skills-Triggers-armorStandManipulate)

