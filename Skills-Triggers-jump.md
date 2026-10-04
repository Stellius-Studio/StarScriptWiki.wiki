## Description
Fires when a player jumps. Paper uses `PlayerJumpEvent`. Spigot recognizes jumps from
`PlayerMoveEvent`, current jump input and the expected upward impulse, including jump boost;
flying and gliding players are excluded.

The Spigot check is a movement heuristic, so altered jump physics or unusual movement can
produce different results. On Spigot, `cancel=true` cancels the matched movement event rather
than a dedicated jump event. See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
None.


## Skill Variables
None.


## Examples
```yaml
Skills:
- particle{p=cloud} @self ~onJump
```
