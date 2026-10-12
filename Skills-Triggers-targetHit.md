## Description

Fires when a projectile hits a target block, before the target produces its redstone pulse and awards hit credit. Uses [`TargetHitEvent`](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/block/TargetHitEvent.html).

Available on **Paper only**. The shooter is the caster when it is an entity; otherwise the caster is anchored at the hit. The projectile is the trigger entity. The target block is a location target.



## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Target block filter using the usual material, tag and block-state syntax. | any |
| projectile | Projectile type names, comma separated. | any |
| shooter | Shooter entity type names, comma separated. Block/non-entity shooters do not match. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this target block hit from emitting a new redstone signal and prevents the player shooter receiving target-hit advancement criteria and statistic credit. It does not cancel the projectile's earlier flight.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-projectile / event-projectile-uuid / event-projectile-object` | Projectile type, UUID and object. |
| `event-shooter / event-shooter-uuid / event-shooter-object` | Shooter type, UUID and object, when the shooter is an entity. |
| `event-player / event-player-uuid` | Shooter's name and UUID, when the shooter is a player. |
| `event-block / event-block-object` | Target block material and Block. |
| `event-block-location-object` | Independent Location snapshot at the target block; separate from the Block object. |
| `event-block-world / event-block-x / event-block-y / event-block-z` | Target block world and coordinates. |
| `event-signal` | Proposed redstone signal strength, from 0 to 15. |
| `event-face` | Hit block face, when available. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onTargetHit{projectile=ARROW;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
