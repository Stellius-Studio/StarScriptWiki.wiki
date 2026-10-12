## Description

Fires before a beacon applies or refreshes one primary or secondary effect on a nearby player. Native source: [BeaconEffectEvent](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/block/BeaconEffectEvent.html).

Available on **Paper only**. The recipient is the caster, trigger entity and default entity target. The origin and location target are at the beacon. Beacon-menu selection is a separate operation: [beaconEffectSelect](Skills-Triggers-beaconEffectSelect).

This callback describes beacon application before the generic potion-effect action. It is not an enchantment callback. An allowed application can subsequently cause provider hooks for generic effect application.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the beacon block with the standard block matcher. | any |
| effect | Namespaced proposed effect IDs, comma separated, such as `minecraft:speed`. | any |
| primary | Match primary (`true`) or secondary (`false`) application. | any |
| minAmplifier / maxAmplifier | Inclusive proposed amplifier bounds; amplifier `0` is level I. | any |
| minDuration / maxDuration | Inclusive proposed duration bounds, in ticks. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Shared option. This callback has no supported earlier-mutation restorer; native cancellation already vetoes this application. | false |

The trigger belongs to `World`. Use `Triggers.World` or its `beaconEffect` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Prevents this application to this recipient. It does not remove an existing effect, disable the beacon, change saved beacon settings, or prevent applications to other players. The beacon can attempt another refresh later.

`cancel=true` acts synchronously after trigger filters, before skill conditions and any `delay=`. A delayed skill cannot veto the application later. For a conditional veto, use `cancelevent` inline with `sync=true`, `delay=0`. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block / event-block-object` | Beacon material and native block object. |
| `event-block-present` | `true`; this callback supplies the beacon location. |
| `event-block-world / event-block-x / event-block-y / event-block-z / event-block-location-object` | Beacon coordinates and independent location snapshot. |
| `event-player / event-player-uuid / event-player-object` | Recipient name, UUID and player object. |
| `event-player-present` | `true`. |
| `event-effect / event-effect-object` | Proposed effect ID and potion-effect value for inspection. The object does not grant an arbitrary native-event mutation mechanism. |
| `event-primary` | Whether this is a primary application. |
| `event-amplifier / event-duration` | Proposed zero-based amplifier and duration in ticks. |
| `event-ambient / event-particles / event-icon` | Proposed effect display flags. |
| `event-restore-supported / event-restore-captured` | Present with `restore=true`; both are `false` for this callback. |

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=3} @origin ~onBeaconEffect{effect=minecraft:speed;primary=true;cancel=true}
```

## See Also

- [beaconEffectSelect](Skills-Triggers-beaconEffectSelect)
- [Triggers](Skills-Triggers)
