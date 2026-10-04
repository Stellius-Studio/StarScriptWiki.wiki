## Description
On Paper, fires through `PlayerElytraBoostEvent`. On Spigot, detects a firework right-click
while the player is gliding through `PlayerInteractEvent`; the click is a boost attempt.

On Paper, `consume=` directly overrides the event's firework-consumption setting before skill
lines run. On Spigot, `consume=false` checks the original hand stack on the next tick and
restores one rocket if vanilla consumed it. Changing that stack in the same tick can prevent
the compensation. `event-consume` describes the requested behavior, not proof of a completed
boost. See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
| Attribute | Description                                           | Default |
|-----------|--------------------------------------------------------|---------|
| consume   | Overrides whether the firework is consumed (`true`/`false`) | vanilla behavior |


## Skill Variables
| Variable        | Description                              |
|-------------------|---------------------------------------------|
| `event-item`        | The material name of the firework used         |
| `event-consume`     | Whether the firework will be consumed (after any `consume=` override) |


## Examples
```yaml
Skills:
- message{m="<aqua>Boosted, firework NOT consumed!"} @self ~onElytraBoost{consume=false}
```


## See Also
- [willconsumefirework](Skills-Conditions-willconsumefirework): condition wrapping `event-consume`.
