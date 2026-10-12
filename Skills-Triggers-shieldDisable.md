## Description

Fires before an attack disables a player's shield. Requires **Paper**. The defending player is the caster and trigger entity; `@targeted` is the attacker.

Cancelling prevents the shield from being disabled and prevents the shield-disable cooldown event from following. It does not cancel the entire attack or its damage. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

The proposed duration can still be changed by a later cooldown listener if the disable is allowed.

See the [PlayerShieldDisableEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerShieldDisableEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| damager | Comma-separated attacker entity types, such as `PLAYER`. | any |
| minCooldown | Minimum proposed shield cooldown in ticks, inclusive. | 0 |
| maxCooldown | Maximum proposed shield cooldown in ticks, inclusive. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-damager` | Attacker entity type. |
| `event-damager-uuid` | Attacker UUID. |
| `event-cooldown` | Proposed shield-disable duration in ticks. |

## Examples

```yaml
Skills:
- message{m="<aqua>Your shield resisted the axe."} @self ~onShieldDisable{damager=PLAYER;cancel=true}
```

## See Also

- [itemCooldown](Skills-Triggers-itemCooldown)
- [damage](Skills-Triggers-damage)

