## Description
On Paper, fires when the server selects an arrow for a bow (`PlayerReadyArrowEvent`).
Cancelling rejects that arrow; the server can try the next arrow and fire this event again.
See the [Paper API](https://jd.papermc.io/paper/1.21.11/com/destroystokyo/paper/event/player/PlayerReadyArrowEvent.html).

On Spigot, fires when the once-per-tick observer notices **bow** use starting. It reports an
available arrow, checking the off hand before inventory contents, with a regular-arrow fallback
for creative mode. This is not the native ammunition-selection hook and does not observe
crossbow loading. `cancel=true` cannot stop the use or select a different arrow.

Use [shootBow](Skills-Triggers-shootBow) for the actual bow/crossbow shot on both platforms.
See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
None.


## Skill Variables
| Variable      | Description                    |
|-----------------|-------------------------------------|
| `event-arrow`     | The material name of the arrow readied |


## Examples
```yaml
Skills:
- message{m="<aqua>Arrow ready!"} @self ~onReadyArrow
```
