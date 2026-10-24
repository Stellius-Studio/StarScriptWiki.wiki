## Description

Removes a player's fake entities and their private colour-team membership. A shared colour team is removed when its last visible member leaves. Aliases: `removefakeentity`, `clearfakeentities`.

Target players with `@self`, `@UUID`, or another player entity targeter. Without a target, `viewer` chooses the player. A group selects all entries in that group; an ID selects matching entries, optionally limited to a group. Use `all=true` explicitly when neither filter is supplied.

Requires PacketEvents.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| id | | Remove entries matching this ID. | no ID filter |
| group | | Remove entries belonging to this group. | no group filter |
| viewer | player | Player used without an entity target: `caster`, `self`, `trigger`, UUID, or exact name. | `caster` |
| all | | Allow removal without an ID or group filter. | `false` |

## Examples

```yaml
ClearMoveHints:
  Skills:
  - removefakeentities{group=board-hints} @self

ClearAllFakeEntities:
  Skills:
  - removefakeentities{all=true} @self
```

## See Also

- [fakeentity](Skills-Mechanics-fakeentity): create private models and clickable outlines.
- [restorefakeblocks](Skills-Mechanics-restorefakeblocks): clear block previews.
- [Per-player fake blocks and entities](Skills-FakeVisuals): ownership, expiry and automatic cleanup.
