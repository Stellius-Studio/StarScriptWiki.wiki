## Description
Overrides the server software name a player's client reports on the F3 debug screen (and to any
client mod/anti-cheat that reads it), via the `minecraft:brand` plugin channel. Real vanilla/Paper
servers send `"vanilla"`/`"Paper"` down this exact channel once at join; resending it later
overwrites what the client displays for the rest of that session.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| brand     | name    | The brand string to show. Required.                | none (required) |


## Examples
```yaml
RebrandServer:
  Skills:
  - setserverbrand{brand="MyNetwork"} @trigger
```


## See Also
- [setplayerdifficulty](Skills-Mechanics-setplayerdifficulty) — another F3-display-only override.
