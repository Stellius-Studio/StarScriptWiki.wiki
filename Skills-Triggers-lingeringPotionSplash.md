## Description

Fires when a lingering potion hits, before its area-effect cloud is created. Uses [`LingeringPotionSplashEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/LingeringPotionSplashEvent.html).

Available on **Paper and Spigot**. The shooter is the caster when it is an entity; otherwise the caster is anchored at the impact. The potion is the trigger entity. The proposed cloud is the entity target.

The cloud is a proposed entity at this point and may never enter the world. Lingering water potions take a separate water-bottle route on Paper and do not create an area-effect cloud through this callback. Use [`areaEffectApply`](Skills-Triggers-areaEffectApply) to react before an existing cloud applies its effects.

## Config

| Attribute | Description | Default |
|---|---|---|
| item | Thrown potion item material filter. | any |
| shooter | Shooter entity type names, comma separated. Block/non-entity shooters do not match. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this lingering potion from creating its area-effect cloud. The potion has already been thrown; cancellation does not refund it.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-projectile / event-projectile-uuid / event-projectile-object` | Projectile type, UUID and entity object. |
| `event-shooter / event-shooter-uuid / event-shooter-object` | Shooter type, UUID and entity object, when the shooter is an entity. |
| `event-player / event-player-uuid` | Shooter's name and UUID, when the shooter is a player. |
| `event-item / event-item-object` | Potion item material and ItemStack. |
| `event-cloud-object / event-cloud-uuid` | Proposed area-effect cloud object and UUID. |
| `event-cloud-radius` | Proposed cloud radius in blocks. |
| `event-cloud-duration` | Proposed cloud duration in ticks. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onLingeringPotionSplash{shooter=PLAYER;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
