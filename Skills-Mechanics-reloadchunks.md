## Description
Attempts to unload and reload server chunks in a square around the targeted player. It saves
each chunk while requesting the unload, then requests the chunk again. This uses Bukkit and
does not require PacketEvents. It operates on shared world chunks, so it is not a per-player
packet refresh.

The server can refuse to unload a chunk. The mechanic does not check the unload result, so a
successful skill result does not guarantee the client received fresh chunk data. Work runs
synchronously; use small radii to limit chunk loading and disk activity.

This does not refresh the client's biome registry. After changing fog or colors in
`biome-effects.yml`, run `/ss reload` and use
[refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles) for the player, or reconnect.
See [Biome Visual Profiles](Examples-BiomeProfiles) for an online editing example.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| radius    | r       | How many chunks out from the player's current chunk to reload, in a square. `0` reloads only the player's own chunk. | `0` |


## Examples
```yaml
# Just the chunk the player is standing in.
ReloadCurrentChunk:
  Skills:
  - reloadchunks @trigger
```

```yaml
# A 5x5 chunk area centered on the player, e.g. after a WorldEdit //paste nearby.
ReloadNearbyChunks:
  Skills:
  - reloadchunks{radius=2} @trigger
```
