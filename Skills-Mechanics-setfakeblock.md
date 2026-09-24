## Description

Shows a different block to one player at the targeted location without changing the real world. `fakeblock` is an alias. The existing `setfakeblock{block=stone}` syntax remains valid.

The casting player is the default viewer. Use `viewer` to select another online player in the same world. Entries are tracked by viewer, group and ID. Recasting an entry replaces it; at a shared block position, the latest entry replaces the previous owner.

Requires PacketEvents. See [Per-player fake blocks and entities](Skills-FakeVisuals) for requirements, limits, chunk replay and lifecycle details. Block overlays refresh once per second and after chunk reloads. Real block updates can briefly appear between refreshes. Client collision prediction follows the fake block, while server physics and interactions use the real block.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| block | material | Bukkit block data, such as `gold_block` or `oak_stairs[facing=north]`. Required. | none |
| id | | Entry ID within its group. Omitted IDs use the world and block coordinates. | location-derived |
| group | | Group used for replacement and cleanup. | `default` |
| viewer | player | `caster`, `self`, `trigger`, an online player's UUID, or their exact name. | `caster` |
| duration | ticks, d | Lifetime in server ticks. `0` lasts until removed; negative values are invalid. | `0` |

## Examples

```yaml
ShowSelection:
  Skills:
  - fakeblock{id=selected;group=board-preview;block=gold_block;duration=100} @Location{world=world;x=10;y=64;z=10}

ClearSelection:
  Skills:
  - restorefakeblocks{id=selected;group=board-preview} @self
```

## See Also

- [restorefakeblocks](Skills-Mechanics-restorefakeblocks): remove overlays and restore current real blocks.
- [fakeentity](Skills-Mechanics-fakeentity): private mob models and glowing move markers.
- [Per-player fake blocks and entities](Skills-FakeVisuals): viewer ownership, expiry, cleanup and examples.
- [setplayerbiome](Skills-Mechanics-setplayerbiome): per-player biome appearance.
