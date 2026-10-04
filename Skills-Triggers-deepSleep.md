## Description
Fires when a player enters deep sleep. Paper uses `PlayerDeepSleepEvent`. Spigot checks sleeping
players once per tick and fires once when a sleeping player's counter reaches 100 ticks,
about five seconds at 20 TPS; waking resets the observation.

On Spigot this is an observation, so `cancel=true` cannot prevent deep sleep and produces a
warning. See [Paper and Spigot](Paper-and-Spigot#observations-cannot-cancel-an-earlier-action).


## Config
None.


## Skill Variables
None.


## Examples
```yaml
Skills:
- message{m="<aqua>You are now deeply asleep."} @self ~onDeepSleep
```
