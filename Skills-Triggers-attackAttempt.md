## Description

Fires when a player attempts to attack an entity, before the damage logic and attack sounds. Requires **Paper**. The attacking player is the caster and trigger entity; `@targeted` is the attempted victim.

Cancelling prevents this attack attempt, including its native attack sounds. It can reject an otherwise attackable entity; it cannot make an entity attackable when `event-will-attack` is `false`. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

Attempts against entities that cannot be attacked arrive already cancelled. `ignorecancelled=true` skips those attempts, along with attempts another listener already cancelled.

See the [PrePlayerAttackEntityEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PrePlayerAttackEntityEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| entity | Comma-separated attempted victim types. | any |
| willAttack | Whether the entity can normally be attacked; `true` or `false`. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-entity` | Attempted victim entity type. |
| `event-will-attack` | Whether this entity can normally be attacked. Other factors can still prevent later damage. |

## Examples

```yaml
Skills:
- message{m="<yellow>Villagers are protected."} @self ~onAttackAttempt{entity=VILLAGER;willAttack=true;cancel=true}
```

## See Also

- [attack](Skills-Triggers-attack)
- [damage](Skills-Triggers-damage)

