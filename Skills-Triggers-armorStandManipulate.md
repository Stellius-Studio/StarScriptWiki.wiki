## Description

Fires before a player places, retrieves or swaps an item on an armor stand. Works on **Paper and Spigot**. The player is the caster and trigger entity; `@targeted` is the armor stand.

Cancelling leaves both the player's item and the armor stand's item unchanged. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

`hand` describes the player hand; `slot` describes the armor stand equipment slot.

See the [PlayerArmorStandManipulateEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerArmorStandManipulateEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| slot | Comma-separated armor stand equipment slots. | any |
| hand | Comma-separated player hands: `HAND`, `OFF_HAND`. | any |
| item | Comma-separated material names of the player's item; `AIR` means an empty hand. | any |
| standItem | Comma-separated material names of the armor stand's item; `AIR` means an empty slot. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-slot` | Armor stand equipment slot being manipulated. |
| `event-hand` | Player hand used for the action. |
| `event-item` | Material of the player's item before the action. |
| `event-stand-item` | Material of the armor stand's item before the action. |

## Examples

```yaml
Skills:
- message{m="<yellow>This display is locked."} @self ~onArmorStandManipulate{cancel=true}
```

## See Also

- [interactEntity](Skills-Triggers-interactEntity)
- [equipSwap](Skills-Triggers-equipSwap)
