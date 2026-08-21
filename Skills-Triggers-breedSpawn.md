## Description
Fires when an entity spawns specifically because of vanilla breeding
(`CreatureSpawnEvent`, filtered to `SpawnReason.BREEDING`). The target is the newly-born
offspring.

This is the offspring's-side equivalent of [breed](Skills-Triggers-breed), which fires from the
*parents'* perspective via `EntityBreedEvent` — use `breedSpawn` when a mob needs different
behavior on being born from breeding versus spawning normally, rather than reacting to the
breeding action itself. In practice this mostly fires for vanilla (non-Mythic) offspring, since
bred mobs only inherit Mythic typing in narrow cases.


## Config
| Attribute | Description | Default |
|-----------|--------------|---------|
| entity | Only fire if the offspring's entity type matches | any |
| mythicmob | Only fire if the offspring is a MythicMobs mob with this internal name | any |


## Skill Variables
| Variable | Description |
|----------|--------------|
| `event-entity` | The offspring's type name |
| `event-mythic-type` | The MythicMobs internal type name (empty if not a MythicMob) |


## Examples
```yaml
Skills:
- message{m="<green>A new cow was just born from breeding!"} @self ~onBreedSpawn{entity=COW}
```


## See Also
- [breed](Skills-Triggers-breed) — fires from the parents' perspective when breeding occurs.
- [totemSpawn](Skills-Triggers-totemSpawn) — the totem-spawn-specific equivalent.
