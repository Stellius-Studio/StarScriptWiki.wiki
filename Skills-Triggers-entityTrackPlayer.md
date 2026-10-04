## Description
Fires when a player starts tracking (rendering/receiving packets for) an entity
(`io.papermc.paper.event.player.PlayerTrackEntityEvent`).

That is the Paper event. Spigot compares tracking-player sets once per tick. Its first sample
can report entities already being tracked, and a start/stop between samples can be missed.
`cancel=true` cannot stop tracking after it has been observed. The player is the caster and
the tracked entity is the target on both platforms. This is client visibility, not mob aggro.
See [Paper and Spigot](Paper-and-Spigot#observations-cannot-cancel-an-earlier-action).


## Config
| Attribute | Description                                 | Default |
|-----------|--------------------------------------------------|---------|
| entity    | Only fire if the tracked entity's type matches      | any     |


## Skill Variables
| Variable       | Description                    |
|----------------|-----------------------------------|
| `event-entity`   | The tracked entity's type name    |


## Examples
```yaml
Skills:
- message{m="<gray>You can now see a nearby <skill.var.event-entity>."} @self ~onEntityTrackPlayer
```
