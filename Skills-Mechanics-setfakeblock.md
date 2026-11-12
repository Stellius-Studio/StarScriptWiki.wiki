## Description

Shows a different block to one player at the targeted location without changing the real world. `fakeblock` is an alias. The existing `setfakeblock{block=stone}` syntax remains valid.

The casting player is the default viewer. Use `viewer` to select another online player in the same world. Entries are tracked by viewer, group and ID. Recasting an entry replaces it; at a shared block position, the latest entry replaces the previous owner.

Requires PacketEvents. See [Per-player fake blocks and entities](Skills-FakeVisuals) for requirements, delivery budgets, chunk replay and lifecycle details. Changes and refreshes use queued chunk-section packets, with refreshes requested every 20 ticks. Real block updates can briefly appear while refresh packets wait. Client collision prediction follows the fake block, while server physics and interactions use the real block.

Individual casts share the same grouped section queue as schematic and addon
bulk previews. A section packet can contain up to 4096 block states; block
changes, packet count and estimated state-byte budgets pace delivery per viewer.
Ordinary fake-block and fake-entity packets share a batch flush. With
`FakeVisuals.BundlePackets: true` and 1.19.4+ server/viewer protocols, supported
packets also use bounded bundles. Older protocols retain ordered writes.
Acceptance starts the lifetime while delivery remains queued. See
[grouped packet delivery](Skills-FakeVisuals#grouped-packet-delivery) for limits
and restored block entity data.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| block | material, b, mat, m, type, t | Bukkit block data, such as `gold_block` or `oak_stairs[facing=north]`. Required. | none |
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
- [loadschematic](Skills-Mechanics-loadschematic): show a complete WorldEdit or FAWE schematic preview.
- [fakeentity](Skills-Mechanics-fakeentity): private mob models and glowing move markers.
- [Per-player fake blocks and entities](Skills-FakeVisuals): viewer ownership, expiry, cleanup and examples.
- [setplayerbiome](Skills-Mechanics-setplayerbiome): per-player biome appearance.
