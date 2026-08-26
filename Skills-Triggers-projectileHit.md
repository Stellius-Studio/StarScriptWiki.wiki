## Description
Fires when a player's projectile hits something (`ProjectileHitEvent`). The target is the hit
entity (if any) or the hit block's location (if any).


## Config
| Attribute  | Description                                                       | Default |
|------------|-----------------------------------------------------------------------|---------|
| projectile | Only fire if the projectile type matches (comma-separated list allowed) | any     |


## Skill Variables
| Variable            | Description                                                              |
|-----------------------|-----------------------------------------------------------------------------|
| `event-projectile`      | The projectile's entity type name                                             |
| `event-hitface`         | The hit block's face name (e.g. `NORTH`) — only set when a block was hit         |
| `event-hitface-x`       | The hit face's unit-vector X delta — only set when a block was hit               |
| `event-hitface-y`       | The hit face's unit-vector Y delta — only set when a block was hit               |
| `event-hitface-z`       | The hit face's unit-vector Z delta — only set when a block was hit               |


## Examples
```yaml
Skills:
- message{m="<aqua>Hit!"} @self ~onProjectileHit
```

The hitface vector, combined with `@targetedLocation{x=;y=;z=}`, reaches the block adjacent to
the hit block (e.g. to remove fire the snowball put itself next to rather than the block it hit):

```yaml
Skills:
- setblock{material=AIR} @targetedLocation{x=<skill.var.event-hitface-x>;y=<skill.var.event-hitface-y>;z=<skill.var.event-hitface-z>} ~onProjectileHit{projectile=SNOWBALL} ?blockType{types=FIRE,SOUL_FIRE}
```


## See Also
- [shoot](Skills-Triggers-shoot) — fires when the projectile is launched.
