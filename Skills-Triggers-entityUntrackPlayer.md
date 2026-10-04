## Description
Fires when a player stops tracking (no longer renders/receives packets for) an entity
(`io.papermc.paper.event.player.PlayerUntrackEntityEvent`).

That is the Paper event. Spigot compares tracking-player sets once per tick, including removal
of a previously tracked entity. A start/stop between samples can be missed, and `cancel=true`
cannot undo an observed untrack. The player is the caster and the entity is the target on both
platforms. See [Paper and Spigot](Paper-and-Spigot#observations-cannot-cancel-an-earlier-action).


## Config
| Attribute | Description                                 | Default |
|-----------|--------------------------------------------------|---------|
| entity    | Only fire if the untracked entity's type matches    | any     |


## Skill Variables
| Variable       | Description                     |
|----------------|------------------------------------|
| `event-entity`   | The untracked entity's type name   |


## Examples
```yaml
Skills:
- message{m="<gray>A nearby <skill.var.event-entity> left your view."} @self ~onEntityUntrackPlayer
```
