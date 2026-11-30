## Description
Fires when a player's projectile hits something (`ProjectileHitEvent`). The target is the hit
entity (if any) or the hit block's location (if any).

`@origin` uses the projectile's position when the server fires the hit event. For a thrown
Bottle o' Enchanting on current Paper, that is the point of impact. Use `@targetedLocation`
for the hit block's coordinates and `@targeted` for the hit entity. The shooter is the caster
and can be addressed with `@self`.


## Config
| Attribute  | Description                                                       | Default |
|------------|-----------------------------------------------------------------------|---------|
| `projectile` | Match a Paper or Spigot projectile name. Accepts a case-insensitive, comma-separated list. | any |

Use the server's Bukkit entity type name, its namespaced ID, or its registered projectile
interface name. For example, `ENDER_PEARL`, `minecraft:ender_pearl`, and `EnderPearl` all match
an ender pearl. `projectile=ARROW,SNOWBALL` matches either type.

### Projectile types

| Group | Current entity type names |
|-------|---------------------------|
| Arrows and tridents | `ARROW`, `SPECTRAL_ARROW`, `TRIDENT` |
| Thrown items | `EGG`, `ENDER_PEARL`, `EXPERIENCE_BOTTLE`, `LINGERING_POTION`, `SNOWBALL`, `SPLASH_POTION` |
| Fireballs and wind charges | `BREEZE_WIND_CHARGE`, `DRAGON_FIREBALL`, `FIREBALL`, `SMALL_FIREBALL`, `WIND_CHARGE`, `WITHER_SKULL` |
| Other projectiles | `FIREWORK_ROCKET`, `FISHING_BOBBER`, `LLAMA_SPIT`, `SHULKER_BULLET` |

The available types depend on your server version. See the entity type references for
[Paper 1.21.11](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html),
[Paper 26.3](https://jd.papermc.io/paper/26.3/org/bukkit/entity/EntityType.html), or
[Spigot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).

### Compatibility names

| Also accepted | Matches |
|---------------|---------|
| `THROWN_EXP_BOTTLE`, `THROWN_EXP_POTION`, `XP_BOTTLE`, `minecraft:xp_bottle`, `ThrownExpBottle` | `EXPERIENCE_BOTTLE` (Bottle o' Enchanting) |
| `FIREWORK`, `FIREWORKS_ROCKET`, `minecraft:fireworks_rocket` | `FIREWORK_ROCKET` |
| `FISHING_HOOK`, `minecraft:fishing_hook`, `FishHook` | `FISHING_BOBBER` |
| `LARGE_FIREBALL`, `LargeFireball` | `FIREBALL` |
| `POTION`, `minecraft:potion`, `THROWN_POTION`, `ThrownPotion` | Splash and lingering potions |
| `TIPPED_ARROW`, `minecraft:tipped_arrow`, `TippedArrow` | Tipped arrows only. `ARROW` matches both plain and tipped arrows. |

`SPLASH_POTION` and `LINGERING_POTION` also distinguish the two thrown items on servers
that report both as `POTION`. `event-projectile` always reports the server's entity type name.

## Skill Variables
| Variable            | Description                                                              |
|-----------------------|-----------------------------------------------------------------------------|
| `event-projectile`      | The projectile's entity type name                                             |
| `event-hitface`         | The hit block's face name (e.g. `NORTH`), only set when a block was hit         |
| `event-hitface-x`       | The hit face's unit-vector X delta, only set when a block was hit               |
| `event-hitface-y`       | The hit face's unit-vector Y delta, only set when a block was hit               |
| `event-hitface-z`       | The hit face's unit-vector Z delta, only set when a block was hit               |


## Examples
Leave `projectile` out to see the type name your server reports for a hit.

```yaml
Skills:
- message{m="Hit with <skill.var.event-projectile>"} @self ~onProjectileHit
```

Match only thrown Bottles o' Enchanting.

```yaml
BottleImpact:
  Trigger: ~onProjectileHit{projectile=EXPERIENCE_BOTTLE}
  Skills:
  - message{m="Your experience bottle hit!"} @self
```

The hitface vector, combined with `@targetedLocation{x=;y=;z=}`, reaches the block adjacent to
the hit block (e.g. to remove fire the snowball put itself next to rather than the block it hit):

```yaml
ExtinguishImpact:
  Skills:
  - skill{s=ExtinguishAdjacentFire} @targetedLocation{x=<skill.var.event-hitface-x>;y=<skill.var.event-hitface-y>;z=<skill.var.event-hitface-z>} ~onProjectileHit{projectile=SNOWBALL} ?variableisset{var=skill.event-hitface}

ExtinguishAdjacentFire:
  TargetConditions:
  - blockType{types=FIRE,SOUL_FIRE} true
  Skills:
  - setblock{material=AIR} @targetedLocation
```


## See Also
- [shoot](Skills-Triggers-shoot): fires when the projectile is launched.

## Hit filters

| Parameter | Checks |
| --- | --- |
| `hitentity` | Type of the entity struck. Accepts namespaced types and comma-separated lists. |
| `hitblock` | [Block filter](Skills-Scripts#block-matcher-filters) for the block struck. |
| `hitface` | Struck block face, such as `UP` or `NORTH`. Accepts comma-separated lists. |

```yaml
Skills:
- message{m="Your arrow hit the top of the stone."} @self ~onProjectileHit{projectile=ARROW;hitblock=STONE;hitface=UP;eventcancelled=false}
```
