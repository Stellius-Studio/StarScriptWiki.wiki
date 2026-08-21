## Description
Fires when a MythicMobs mob is spawned specifically via its `Totem` spawner option
(`MythicMobSpawnEvent`, filtered to `SpawnReason.TOTEM`) — as opposed to any other spawn method
(command, natural, summon, dispenser, etc). The target is the spawned entity.

Distinct from [entitySpawn](Skills-Triggers-entitySpawn), which fires for every spawn regardless
of reason — use this one when a mob needs different behavior specifically for totem-triggered
spawns.


## Config
| Attribute | Description | Default |
|-----------|--------------|---------|
| mythicmob | Only fire if the entity is a MythicMobs mob with this internal name | any |


## Skill Variables
| Variable | Description |
|----------|--------------|
| `event-mythic-type` | The MythicMobs internal type name |


## Examples
```yaml
Skills:
- message{m="<gold>A totem has summoned its guardian!"} @self ~onTotemSpawn{mythicmob=TotemGuardian}
```


## See Also
- [entitySpawn](Skills-Triggers-entitySpawn) — fires for every spawn, any reason.
- [breedSpawn](Skills-Triggers-breedSpawn) — the breeding-specific equivalent.
