## Description
Repaints the chunks around a player with a different biome, visible ONLY to that player — a
client-side illusion via PacketEvents. The server's real biome data, and every other player's
view of the same chunks, is untouched. Use [changebiome](Skills-Mechanics-changebiome) instead if
you want a REAL, server-truth biome change everyone sees.

`biome=` names one of vanilla's ~60 registered biomes (e.g. `plains`, `desert`, `the_end`).

Paints the player's full loaded Y column at each targeted chunk X/Z — biome data is stored per
4×4×4 section, but the packet this uses always replaces every section in a chunk column at once,
so there's no partial-height option.

Reverts automatically once the player leaves render distance and the chunk naturally reloads
with the server's real biome. There's no separate "clear" call — repaint with the real biome name
to undo immediately, or use [reloadchunks](Skills-Mechanics-reloadchunks) to force an unload/reload.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| biome     |         | Vanilla biome name (e.g. `plains`, `desert`, `the_end`). Required. | none (required) |
| radius    | r       | How many chunks out from the player's current chunk to paint, in a square. `0` paints only the player's own chunk. | `0` |


## Examples
```yaml
IllusionOfWinter:
  Skills:
  - setplayerbiome{biome=snowy_plains;radius=3} @trigger
```


## See Also
- [changebiome](Skills-Mechanics-changebiome) — a REAL, permanent-or-temporary biome change, visible to everyone, with rollback.
- [reloadchunks](Skills-Mechanics-reloadchunks) — force-refresh a player's chunks (e.g. to revert an illusion early).
