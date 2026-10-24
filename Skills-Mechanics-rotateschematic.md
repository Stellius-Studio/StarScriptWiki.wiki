## Description

Rotates an existing viewer-only schematic preview without rereading its file
or resetting its lifetime. Aliases: `rotatepreview`, `rotateschematicpreview`,
`schematicrotate`. Requires PacketEvents and a preview created by
[loadschematic](Skills-Mechanics-loadschematic).

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `id` | | Existing preview ID. | `schematic` |
| `group` | | Existing preview group. | `schematics` |
| `viewer` | `player` | `caster`, `self`, `trigger`, online UUID or exact name. A player target overrides this option. | `caster` |
| `rotation` | `rot`, `r`, `angle` | Integer multiple of 90 degrees; accepts placeholders. | `90` |
| `relative` | `add` | Add to the current rotation when true; set the absolute rotation when false. | `true` |
| `var` | `variable` | Result prefix, nonblank and at most 128 characters. | `schematic` |

ID, group and viewer also accept placeholders. `relative` and `var` are fixed
when the skill line is loaded.
An angle can read a prior output such as `<skill.var.schematic_rotation>`;
incoming variables are preserved while the new result fields are reset.

## Examples

These are separate actions for a player caster. Set the integer skill variable
`turn` to a multiple of 90 before invoking `TurnHousePreview`:

```yaml
PreviewHouse:
  Skills:
  - loadschematic{schem=house;source=mythic;id=house;group=build-preview;time=2m} @origin

TurnHousePreview:
  Skills:
  - rotateschematic{id=house;group=build-preview;rotation=<skill.var.turn>;relative=true;viewer=caster;var=house_preview}

SetHouseRotation:
  Skills:
  - rotatepreview{id=house;group=build-preview;rotation=180;relative=false} @self

BuildHouse:
  Skills:
  - pastepreview{id=house;group=build-preview;pasteid=house-build;bpt=0} @self
```

With `relative=true`, `rotation=90` adds one quarter-turn. With
`relative=false`, repeated `rotation=180` calls keep the same 180-degree
orientation. Negative angles and full turns normalize to `0`, `90`, `180`, or
`270`. Values such as 45 fail.

Positive rotation follows MythicMobs/WorldEdit Y rotation: a 90-degree turn
maps relative `(x, y, z)` to `(z, y, -x)` and turns east-facing blocks north.
Positions and directional block states rotate together.

## Placement and lifetime

Rotation retains the original anchor, source, centering, offsets and expiry.
It does not recenter the newly rotated bounding box. The former footprint is
replaced, including restoration of positions it no longer covers. Rejected
rotations leave the existing preview intact. Expired, cleared or missing
previews return `PREVIEW_NOT_FOUND`.

Use [pasteschematicpreview](Skills-Mechanics-pasteschematicpreview) to paste
the current orientation into the real world at that same retained placement.
The rotation mechanic itself only changes the preview.

## Results

For `var=schematic`:

| Variable | Meaning |
| --- | --- |
| `<skill.var.schematic_success>` | `true` after the rotated preview is accepted; otherwise `false`. |
| `<skill.var.schematic_error>` | Empty on success; error code otherwise. |
| `<skill.var.schematic_rotation>` | Current normalized angle. |
| `<skill.var.schematic_x>`, `_y`, `_z` | Original rotation anchor after load-time centering and offsets. |
| `<skill.var.schematic_count>` | Number of preview block states. |
| `<skill.var.schematic_name>` | Original source name. |
| `<skill.var.schematic_source>` | `mythic` or `worldedit`. |
| `<skill.var.schematic_center>` | Whether Mythic centering was used. |
| `<skill.var.schematic_pasteair>` | Retained air inclusion setting. |

Rotation does not write a new `_ticks` value. Check `_success` before using
the result; acceptance does not confirm that all queued packets reached the
client. Other failures include `INVALID_CONFIG`, `INVALID_TARGET`, and
`PREVIEW_REJECTED`.

## See Also

- [loadschematic](Skills-Mechanics-loadschematic): load a source, select placement and set the initial angle.
- [pasteschematicpreview](Skills-Mechanics-pasteschematicpreview): paste the current preview into the real world.
- [restorefakeblocks](Skills-Mechanics-restorefakeblocks): clear a preview early.
