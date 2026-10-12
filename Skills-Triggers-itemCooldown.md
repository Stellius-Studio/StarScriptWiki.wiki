## Description

Fires before a player receives or changes an item cooldown. Requires **Paper**. The player is the caster, trigger entity and default target.

Cancelling prevents this cooldown update. It does not undo the item use or a separate action that requested the cooldown. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

The trigger listens to the cooldown-group event once, including item-specific subclasses. Use the actual group assigned to the item; custom items can share a group across different materials.

See the [PlayerItemGroupCooldownEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerItemGroupCooldownEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| group | Comma-separated namespaced cooldown groups, such as `minecraft:ender_pearl`. | any |
| minCooldown | Minimum requested duration in ticks, inclusive. | 0 |
| maxCooldown | Maximum requested duration in ticks, inclusive. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-group` | Namespaced cooldown group. |
| `event-cooldown` | Requested duration in ticks; `0` removes an existing cooldown. |

## Examples

```yaml
Skills:
- message{m="<aqua>Pearl cooldown suppressed."} @self ~onItemCooldown{group=minecraft:ender_pearl;minCooldown=1;cancel=true}
```

## See Also

- [shieldDisable](Skills-Triggers-shieldDisable)
- [interact](Skills-Triggers-interact)

