## Description

Fires before a player collects an experience orb. Requires **Paper**. The player is the caster and trigger entity; `@targeted` is the orb.

Cancelling leaves the orb in the world and prevents this pickup. This does not change the orb's experience value. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

The amount belongs to the orb, before any later mending or experience handling. A cancelled orb may produce another attempt while the player remains nearby.

See the [PlayerPickupExperienceEvent API](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/player/PlayerPickupExperienceEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| minExperience | Minimum experience stored in the orb, inclusive. | 0 |
| maxExperience | Maximum experience stored in the orb, inclusive. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-experience` | Experience stored in the orb at this event. |
| `event-orb-uuid` | UUID of the orb being collected. |

## Examples

```yaml
Skills:
- message{m="<yellow>You cannot collect this experience here."} @self ~onPickupExperience{minExperience=5;cancel=true}
```

## See Also

- [itemMend](Skills-Triggers-itemMend)
- [itemPickup](Skills-Triggers-itemPickup)
