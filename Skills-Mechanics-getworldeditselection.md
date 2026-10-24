## Description

Reads a player's current WorldEdit/FAWE selection into skill variables.
Available in Free and Premium with WorldEdit or FastAsyncWorldEdit enabled.
PacketEvents is not required. The mechanic reads selection geometry without
capturing blocks, loading chunks or enforcing the block-map capture limit.

Aliases: `readworldeditselection`, `weselection`, `faweselection`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Online owner: caster/self, trigger, UUID or exact name. Supports placeholders. An entity target directly selects that player. | `caster` |
| `var` | `variable` | Result variable prefix, nonblank and at most 128 characters. | `selection` |

## Result variables

For `var=selection`, read `<skill.var.selection_FIELD>`:

| Field | Meaning |
| --- | --- |
| `success`, `error` | Read/mutation success and an error code; successful calls use an empty error. |
| `complete` | Whether the provider considers the selection fully defined. |
| `selected` | Whether a point or complete selection exists. |
| `world`, `type` | Selection world and the provider's selector name, such as `cuboid`. |
| `min_x`, `min_y`, `min_z` | Inclusive minimum block bounds, or 0 while incomplete. |
| `max_x`, `max_y`, `max_z` | Inclusive maximum block bounds, or 0 while incomplete. |
| `volume` | Bounding-box volume as a decimal string; 0 while incomplete. |

Reading an empty or incomplete selection succeeds with `complete=false`.
`volume` counts all positions in the bounding box, including air and positions
outside a noncuboid shape. Very large volumes saturate at Java's maximum long
value. No selected blocks are scanned.

Common errors include `INVALID_TARGET`, `WORLDEDIT_UNAVAILABLE`,
`WORLDEDIT_INCOMPATIBLE`, `WORLD_NOT_FOUND` and `SELECTION_FAILED`.
The same result fields are used by
[setworldeditselection](Skills-Mechanics-setworldeditselection) and
[clearworldeditselection](Skills-Mechanics-clearworldeditselection).

## Examples

```yaml
InspectSelection:
  Skills:
  - getworldeditselection{var=area} @self
  - message{m="Complete=<skill.var.area_complete>, type=<skill.var.area_type>, volume=<skill.var.area_volume>"} @self
```

Use [mapblocks](Skills-Mechanics-mapblocks) with `selection=true` when reusable
block-state capture is needed. Its separate capture-volume limits still apply.
