## Description

Checks whether the target entity's block position or target location lies
inside a player's actual WorldEdit/FAWE selection shape. Available in Free and
Premium with WorldEdit or FastAsyncWorldEdit enabled; PacketEvents is not
required. This respects noncuboid geometry rather than only bounding corners.

Aliases: `weselectioncontains`, `faweselectioncontains`, `inweselection`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Owner: caster/self, trigger, online UUID or exact name; `target` uses an entity target's selection. Supports placeholders. | `caster` |

The target and selection must share a world. Incomplete selections, offline
owners, provider errors and asynchronous checks return false. No chunks or
blocks are loaded. There is no capture-volume limit.

## Examples

```yaml
Skills:
- message{m="You are inside your selected area."} @self ?worldeditselectioncontains
- effect:particles{particle=happy_villager;amount=8} @origin ?worldeditselectioncontains{player=trigger}
```

See [hasworldeditselection](Skills-Conditions-hasworldeditselection) and
[worldeditselectionvolume](Skills-Conditions-worldeditselectionvolume).
