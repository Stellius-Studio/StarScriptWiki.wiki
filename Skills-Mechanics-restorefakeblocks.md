## Description

Removes fake block overlays and sends the current real block state to the viewer, including block entity data such as sign text. Aliases: `restorefakeblock`, `clearfakeblocks`, `removefakeblock`.

Target players with `@self`, `@UUID`, or another player entity targeter. Without a target, `viewer` chooses the player. A location target restores the overlay at that position for `viewer`, without applying the ID or group filters.

Requires PacketEvents. Restoration reads the current world state when its queued updates are sent, including changes made since the preview began. Normal restoration shares `FakeVisuals.MaxBlockChangesPerTick`, `MaxBlockStateBytesPerTick` and `MaxBlockPacketsPerTick` with other block overlays, so a large cleanup can take several ticks. The byte budget estimates section block-state payload; restored block entity NBT uses the shared packet-count budget.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| id | | Remove entries matching this ID. | no ID filter |
| group | | Remove entries belonging to this group. | no group filter |
| viewer | player | Player used with a location target or no target: `caster`, `self`, `trigger`, UUID, or exact name. | `caster` |
| all | | Allow removal without an ID or group filter. A location target does not require this. | `false` |

## Examples

```yaml
ClearSelection:
  Skills:
  - restorefakeblocks{id=selected;group=board-preview} @self

RestorePreviewPosition:
  Skills:
  - restorefakeblock @Location{world=world;x=10;y=64;z=10}

ClearAllFakeBlocks:
  Skills:
  - restorefakeblocks{all=true} @self
```

## See Also

- [setfakeblock](Skills-Mechanics-setfakeblock): create a private block preview.
- [loadschematic](Skills-Mechanics-loadschematic): preview and clear a schematic using one ID and group.
- [removefakeentities](Skills-Mechanics-removefakeentities): clear private mob models.
- [Per-player fake blocks and entities](Skills-FakeVisuals): ownership, expiry and automatic cleanup.
