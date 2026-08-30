## Description
Drives the real villager ⇄ zombie-villager conversion — including the vanilla particle / sound /
shaking cure countdown — not just a bare type swap. Targets the caster or the skill's entity
target.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| to        | target, t | `villager` / `cure` — target must be a **ZombieVillager**; starts the cure countdown, finishing as a full Villager that keeps its profession and type (vanilla normally needs weakness + a golden apple; this triggers it directly). `zombie` / `zombify` — target must be a **Villager**; spawns a ZombieVillager in its place (profession, type, age carried over) and removes the villager. | cure |
| time      | ticks   | Cure countdown length in ticks (cure direction only). `-1` stops an in-progress cure. | 100 |


## Examples
```yaml
CurePlague:
  Skills:
  - convertvillager{to=cure;time=60} @target

Outbreak:
  Skills:
  - convertvillager{to=zombify} @target
```


## Notes
- Bukkit exposes no "infect" event that keeps the same entity, so the zombify direction is a
  clean replace, not an in-place mutation.


## Aliases
`villagerconvert`
