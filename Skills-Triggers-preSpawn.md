## Description
On Paper, uses `PreCreatureSpawnEvent` before entity construction. It covers the spawn cases
supported by that early event, including natural/spawner attempts, rather than every creature
spawn. An attempt may still fail later. Keep frequent spawn scripts lightweight.

Paper's event implements `Cancellable`, so `cancel=true` cancels the current attempt. Its
separate abort flag also controls whether the spawning process should stop trying further
attempts; StarScript's generic cancellation does not set that flag. See the
[Paper API](https://jd.papermc.io/paper/1.21.11/com/destroystokyo/paper/event/entity/PreCreatureSpawnEvent.html).

On Spigot, this trigger uses `CreatureSpawnEvent`, after the entity has been constructed but
while the spawn can still be cancelled. It can cover spawn reasons that do not reach Paper's
early event. Both paths expose location, type and reason rather than an entity target, so do
not assume a spawned entity is available to manipulate from this trigger.
See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
| Attribute | Description                              | Default |
|-----------|---------------------------------------------|---------|
| entity    | Only fire if the about-to-spawn entity's type matches | any |


## Skill Variables
| Variable       | Description                          |
|----------------|-----------------------------------------|
| `event-entity`   | The about-to-spawn entity's type name  |
| `event-reason`   | The `CreatureSpawnEvent.SpawnReason` name |


## Examples
```yaml
Skills:
- message{m="<gray>A zombie is about to spawn nearby."} ~onPreSpawn{entity=ZOMBIE}
```
