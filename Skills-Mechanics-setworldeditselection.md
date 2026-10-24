## Description

Sets one WorldEdit/FAWE selection point at the target location. Available in
Free and Premium with WorldEdit or FastAsyncWorldEdit enabled. PacketEvents is
not required. No real blocks are changed.

Aliases: `weselect`, `faweselect`, `setselectionpoint`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Online selection owner: caster/self, trigger, UUID or exact name. Supports placeholders. | `caster` |
| `point` | `corner`, `pos` | `1`/`primary` or `2`/`secondary`. Supports placeholders. | `1` |
| `shape` | `selector` | `keep` preserves the current selector; `cuboid` explicitly switches to a cuboid selector when needed. Supports placeholders. | `keep` |
| `var` | `variable` | Result variable prefix. | `selection` |

The location target supplies the point; an untargeted cast uses the skill
origin. Coordinates are floored to blocks and must be inside the world's
height range. Selection may reference unloaded chunks. Moving a selection to
another world follows WorldEdit's normal behavior, which clears the old points.

`shape=keep` preserves polygonal, extending and other WorldEdit selector
behavior. For polygons, setting point 2 adds a secondary vertex according to
that selector. Explicit `shape=cuboid` replaces a different selector and starts
fresh. The mechanic uses WorldEdit's actor selection limits and CUI notification.

## Examples

```yaml
SelectFirstPoint:
  Skills:
  - setworldeditselection{point=1;shape=cuboid} @origin

SelectSecondPoint:
  Skills:
  - setworldeditselection{point=2} @origin
  - message{m="Complete=<skill.var.selection_complete>, volume=<skill.var.selection_volume>"} @self
```

## Result variables

See [getworldeditselection](Skills-Mechanics-getworldeditselection) for the
shared result fields. The selection observer can emit
[onWorldEditSelection](Skills-Triggers-worldeditSelection) after the configured
poll interval. This is an observed change, so multiple changes in one interval
may be coalesced.
