## Description
Overrides the chunk view-distance value shown on a player's client, via PacketEvents.

Display-only — this does not itself change how far the server actually sends chunks to that
player (that's the server's real per-player/world view distance, e.g. Paper's own
`Player#setViewDistance(int)`). It only changes the number/render behavior the client is told to
use, independent of what the server is actually doing. Combine with Paper's own view-distance
API if you want the real send radius to match what's displayed.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| distance  | d       | The view-distance value to show the client, in chunks. Must be at least 2. | `10` |


## Examples
```yaml
SetPlayerViewDistance:
  Skills:
  - setviewdistance{distance=6} @trigger
```


## See Also
- [setsimulationdistance](Skills-Mechanics-setsimulationdistance) — the equivalent for simulation distance.
