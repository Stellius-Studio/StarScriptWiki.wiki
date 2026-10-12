## Description

Fires when an entity decides to explode, before the native explosion starts. Native source: [ExplosionPrimeEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/ExplosionPrimeEvent.html).

Available on **Paper and Spigot**. The explosive entity is the caster, trigger entity and default entity target. The origin is its location. Examples include a creeper completing its fuse or primed TNT reaching detonation.

This detonation decision is later than the block ignition covered by [tntPrime](Skills-Triggers-tntPrime), and earlier than the explosion's block-destruction phase covered by [explode](Skills-Triggers-explode).

## Config

| Attribute | Description | Default |
|---|---|---|
| entity | Explosive entity type names, comma separated. | any |
| fire | Match whether the proposed explosion creates fire. | any |
| minRadius / maxRadius | Inclusive proposed explosion-radius bounds. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Shared option. This callback has no separate earlier-mutation restorer; it does not revive/refund an expired explosive. | false |

The trigger belongs to `Entity`. Use `Triggers.Entity` or its `explosionPrime` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Prevents this native explosion from starting, including its ensuing explosion damage and block destruction. Entity cleanup remains source-specific: a cancelled creeper detonation resets its ignition/swell, while expired primed TNT is still removed. It does not refund TNT or undo earlier ignition.

`cancel=true` acts synchronously after trigger filters, before skill conditions and before any `delay=`. A delayed body cannot stop the explosion later. For a conditional veto, use `cancelevent` inline with `sync=true`, `delay=0`. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Explosive entity type, UUID and native entity object. |
| `event-radius` | Proposed explosion radius. |
| `event-fire` | Whether the proposed explosion creates fire. |
| `event-restore-supported / event-restore-captured` | Present with `restore=true`; both are `false` for this callback. |

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=6} @origin ~onExplosionPrime{entity=CREEPER;maxRadius=3;cancel=true}
```

## See Also

- [tntPrime](Skills-Triggers-tntPrime)
- [explode](Skills-Triggers-explode)
- [Triggers](Skills-Triggers)
