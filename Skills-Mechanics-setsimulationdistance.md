## Description
Overrides the simulation-distance value shown on a player's client, via PacketEvents.

Display-only, same caveat as [setviewdistance](Skills-Mechanics-setviewdistance): it doesn't
change what the server actually simulates around the player, just the number/behavior the client
is told to use.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| distance  | d       | The simulation-distance value to show the client, in chunks. Must be at least 2. | `10` |


## Examples
```yaml
SetPlayerSimulationDistance:
  Skills:
  - setsimulationdistance{distance=6} @trigger
```


## See Also
- [setviewdistance](Skills-Mechanics-setviewdistance) — the equivalent for view distance.
