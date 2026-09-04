## Description
Forces the chunks around a player to unload and immediately reload server-side, so any change the
client wouldn't otherwise notice (biome-color-affecting datapack/WorldEdit edits, block changes
made while the player wasn't nearby, etc.) gets naturally resent through the server's normal
chunk-tracking pipeline.

Pure Bukkit under the hood, not PacketEvents, so no dependency required. Synchronous: forces an
actual chunk unload+reload-from-disk rather than an in-memory resend, so a large `radius=` on a
busy server can be noticeably heavier than a single-chunk call.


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
