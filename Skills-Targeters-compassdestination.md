## Description

`@compassDestination` returns the player's current general compass target, including targets
set by plugins through `Player#setCompassTarget`. It does not inspect a held lodestone
compass or recovery compass. The player must be online because this is live compass state.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `player` | Player name or UUID; accepts Mythic placeholders. | Inherited player targets, then player caster, then player trigger. |
| `world` | Loaded world name or UUID; accepts placeholders. Filters the compass destination. | Any destination world. |

Explicit unknown or blank player/world values, an offline player, and world mismatches
return no location. Duplicate inherited players are selected once.

## Examples

```yaml
ShowCompassDestination:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @compassDestination

ShowPlayerCompass:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @compassDestination{player=finder17}
```

## See also

- [Targeters](Skills-Targeters)
