## Description

Fires before a player confirms a beacon's primary and secondary effects. Requires **Paper**. The player is the caster and trigger entity; the event origin and location target are the beacon.

Cancelling prevents the beacon settings from being applied or saved and keeps the payment item. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

The selected effects are read before the change. They are different from effects later applied to players near the beacon.

See the [PlayerChangeBeaconEffectEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerChangeBeaconEffectEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block | [Block matcher](Skills-Scripts#block-matcher-filters) for the beacon. | any |
| primary | Comma-separated namespaced primary effects, such as `minecraft:speed`; `none` matches no effect. | any |
| secondary | Comma-separated namespaced secondary effects, such as `minecraft:regeneration`; `none` matches no effect. | any |
| consumeItem | Whether the event currently intends to consume the payment item; `true` or `false`. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Beacon block material. |
| `event-primary` | Proposed primary effect key, or `none`. |
| `event-secondary` | Proposed secondary effect key, or `none`. |
| `event-consume-item` | Whether the event currently intends to consume the payment item if allowed. |

## Examples

```yaml
Skills:
- message{m="<yellow>Regeneration beacons are disabled here."} @self ~onBeaconEffectSelect{secondary=minecraft:regeneration;cancel=true}
```

## See Also

- [inventoryClick](Skills-Triggers-inventoryClick)
