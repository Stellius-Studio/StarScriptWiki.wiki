## Description

`~onWorldEditSelection` observes a player's WorldEdit/FAWE selection changing.
Alias: `~onFaweSelection`. Available in Free and Premium with WorldEdit or
FastAsyncWorldEdit enabled. PacketEvents is not required.

WorldEdit exposes mutable selection sessions rather than one generic native
selection-change event. StarScript samples public selection geometry on the
server thread every `WorldEdit.SelectionPollTicks` ticks (default 5; clamped to
1 through 1200). Wand selections, commands and other plugins' API changes are
observed. Multiple edits within an interval can coalesce into one notification.
This is a completed observation and cannot cancel the original selection change.

The initial selection when monitoring starts or a player joins is a silent
baseline. Unchanged samples do not repeat. Provider failures and unloaded
selection worlds do not produce false clear events. The first successful
sample after an unavailable period silently establishes a fresh baseline.
Shape geometry is checked,
including polygon/hull changes that leave the bounding box unchanged.

## Filters

| Filter | Aliases | Meaning |
| --- | --- | --- |
| `world` | `w` | Selection world name. Clear events use the previous selected world. |
| `type` | `shape` | Provider selector name, such as `cuboid`. Clear events use the previous type. |
| `change` | | `POINT`, `COMPLETE` or `CLEAR`. |

Player is caster, trigger and default entity target. The skill origin is the
player's location. Bounds are context variables rather than implicit location
targets.

## Skill variables

Read these as `<skill.var.NAME>`:

| Variable | Meaning |
| --- | --- |
| `event-source` | `WORLDEDIT`. |
| `event-provider` | Enabled provider's plugin name. |
| `event-player`, `event-player-uuid` | Selection owner identity. |
| `selection-change` | `POINT`, `COMPLETE` or `CLEAR`. |
| `selection-observed` | `true`. |
| `selection-complete`, `selection-selected` | Current completeness and selected-point flags. |
| `selection-world`, `selection-type` | Current selection world and selector name. |
| `selection-volume` | Current bounding-box volume, or `0` while incomplete. |
| `selection-min-x`, `selection-min-y`, `selection-min-z` | Inclusive minimum block bounds; 0 while incomplete. |
| `selection-max-x`, `selection-max-y`, `selection-max-z` | Inclusive maximum block bounds; 0 while incomplete. |

All current state fields also have a `selection-previous-` form, such as
`selection-previous-complete`, `selection-previous-world` and
`selection-previous-min-x`. Those preserve the prior complete area's geometry
after a clear. Bounding volume includes air and positions outside noncuboid
shapes; it does not count non-air blocks.

## Examples

```yaml
ObserveMySelection:
  Skills:
  - message{m="Selection <skill.var.selection-change> (<skill.var.selection-type>)"} @self ~onWorldEditSelection
```

See [onWorldEditSelectionComplete](Skills-Triggers-worldeditSelectionComplete)
and [onWorldEditSelectionClear](Skills-Triggers-worldeditSelectionClear).
