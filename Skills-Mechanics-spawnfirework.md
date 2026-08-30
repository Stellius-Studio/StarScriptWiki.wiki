## Description
Spawns a **firework rocket entity** at the target location. Distinct from the
[`fireworkscomponent`](Skills-Mechanics-fireworkscomponent) /
[`fireworkexplosioncomponent`](Skills-Mechanics-fireworkexplosioncomponent) mechanics, which edit
a firework *item*. Skript's "launch firework".


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| effects   | effect, e | One or more `;`-separated explosion specs, each in the same `shape:colors:fade:trail:flicker` grammar `fireworkexplosioncomponent` uses, e.g. `largeball:#FF0000,#FFFFFF:#000000:true:true` | (none) |
| power     | flight, p | Flight duration, `0`–`127` — higher flies longer before detonating | 1 |
| detonate  |         | `true` explodes immediately with no flight | false |


## Examples
```yaml
Celebrate:
  Skills:
  - spawnfirework{effects=largeball:#FFD700,#FFFFFF:#FF4500:true:true;power=2} @Origin

InstantBurst:
  Skills:
  - spawnfirework{effects=burst:#00FFFF:true:false;detonate=true} @target
```


## Aliases
`launchfirework`
