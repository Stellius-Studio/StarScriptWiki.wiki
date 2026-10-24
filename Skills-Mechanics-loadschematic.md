## Description

`loadschematic` shows a schematic as temporary, viewer-only fake blocks. It
works in Free and Premium with PacketEvents and either WorldEdit or FAWE
installed. The schematic supplies block states; the mechanic does not paste
real blocks, spawn schematic entities, or apply block entity NBT such as sign
text or container contents. Use [rotateschematic](Skills-Mechanics-rotateschematic) to turn an existing
preview, then [pasteschematicpreview](Skills-Mechanics-pasteschematicpreview)
to place its current shape in the real world.
Native MythicMobs paste retains its separate Mythic Premium requirement.

## Show a preview

This example explicitly uses WorldEdit's configured schematic directory and
saved clipboard origin:

```yaml
PreviewHouse:
  Skills:
  - loadschematic{schem=house.schem;source=worldedit;id=house;group=build-preview;time=10s;viewer=caster} @origin

ClearHousePreview:
  Skills:
  - restorefakeblocks{id=house;group=build-preview} @self
```

`previewschematic` and `fakeschematic` are aliases. `source=auto`, the default,
first asks MythicMobs to resolve the schematic through its registered files,
pack schematic folders, and standard FAWE/WorldEdit schematic folders. It then
falls back to WorldEdit's configured schematic directory and the provider's
`schematics` folder. `source=mythic` requires Mythic resolution;
`source=worldedit` goes directly to WorldEdit's configured directories.

Names may include relative subfolders. `.schem` and `.schematic` files are
supported; Mythic lookup tries the original name before adding these
extensions. WorldEdit directory lookup tries `.schem` before `.schematic` when
the extension is omitted. Absolute paths and directory escapes are rejected.
Files must be nonempty and no larger than 16 MiB. WorldEdit reads the clipboard,
so its installed version must understand the format. Reading and conversion
run synchronously; keep frequently loaded previews small.

The target supplies the destination world and block position. Without a
targeter, the mechanic uses the skill origin. The viewer must be online in
that world. Placement follows the resolved source:

- A Mythic-resolved file defaults to Mythic's `center=true`: subtract half of
  each original bounding dimension, rounded down, from the target and use the
  minimum corner as the rotation origin. This includes vertical centering.
- A WorldEdit-resolved file defaults to aligning its saved clipboard origin
  with the target. `source=worldedit` preserves this placement even when
  Mythic also knows the file.

Set `center=true` or `center=false` explicitly to use Mythic placement with
either source. `center=false` uses the saved clipboard origin. For the legacy
minimum-corner placement without centering, use `respectorigin=false`.
`respectorigin=true` uses the saved origin. Supplying both `center` and
`respectorigin` is invalid, including their aliases.

Offsets are added after centering, in world X/Y/Z directions. Target and
offset coordinates are floored to block coordinates. `rotation` accepts
integer multiples of 90, including negative values and complete turns.
Positive 90 follows Mythic/WorldEdit Y rotation: `(x, y, z)` becomes
`(z, y, -x)`, and an east-facing block turns north. The original centering
offset is retained when rotating; rotated dimensions are not recentered.
Block positions and directional states rotate together. Mirroring is not
supported.

```yaml
PreviewAtCorner:
  Skills:
  - loadschematic{schem=house.schem;source=worldedit;respectorigin=false;rotation=90;ticks=200} @Location{world=world;x=100;y=64;z=100}
```

## Attributes

| Option | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `schem` | `schematic`, `s`, `name` | required | Mythic schematic name or relative WorldEdit file. |
| `source` | | `auto` | `auto`, `mythic`, or `worldedit` lookup. |
| `id` | | `schematic` | Preview ID within its group. |
| `group` | | `schematics` | Fake-block group used for replacement and cleanup. |
| `viewer` | `player` | `caster` | `caster`, `self`, `trigger`, an online player's UUID, or exact name. |
| `duration` | `ticks`, `time`, `d` | `200` | Lifetime in server ticks, or a value with a duration suffix. |
| `includeair` | `pasteair`, `air`, `a` | `false` | Include air in the preview and any later paste. |
| `center` | `c` | source-dependent | Mythic centering when true; saved-origin alignment when false. |
| `respectorigin` | `clipboardorigin`, `useorigin` | source-dependent | Legacy saved-origin/minimum-corner alignment; do not combine with `center`. |
| `rotation` | `rot`, `r` | `0` | Initial Y rotation, in multiples of 90 degrees. |
| `xoffset` | `xo`, `x` | `0` | World X offset after centering. |
| `yoffset` | `yo`, `y` | `0` | World Y offset after centering. |
| `zoffset` | `zo`, `z` | `0` | World Z offset after centering. |
| `maxblocks` | `limit` | `32768` | Maximum schematic bounding volume, from 1 through 32768. |
| `var` | `variable` | `schematic` | Result skill-variable prefix, nonblank and at most 128 characters. |

Schematic name, source, ID, group, viewer, duration, limit, rotation and offsets
accept MythicMobs placeholders. The result prefix, air option, centering and
origin alignment are configured when the skill line is loaded.

Bare duration values are ticks: `ticks=200` and `time=200` both mean 200 server
ticks. Suffixes `t`, `s`, `m`, `h`, and `d` mean ticks, seconds, minutes, hours,
and days. For example, `time=10s` means 200 ticks, and `time=1m` means 1200.
Fractional ticks round upward. `0` explicitly keeps the preview until removed.
Malformed, negative, nonfinite, or out-of-range durations fail. Durations use
server ticks, so lag can increase their elapsed wall-clock time.

## Limits and results

The bounding-volume limit counts air and every position in the schematic's
bounding box. Omitting air does not bypass it. The recorded fake blocks also
share `FakeVisuals.MaxBlocksPerPlayer` with the viewer's other block overlays;
its default is 32768. Destination blocks must fit the world height and
coordinate bounds.

Recasting the same viewer, group and ID replaces the whole previous preview,
including positions no longer present in the new schematic. Each block belongs
to one overlay at a time; a newer overlay at an occupied position takes
ownership. Clearing the old preview does not erase a newer owner's block.
Removal and expiry restore the current real world state.
An all-air schematic with `includeair=false` succeeds with zero blocks and
clears the previous preview with that ID and group.

With the default ID and group, clear the whole preview using
`restorefakeblocks{id=schematic;group=schematics}` with a player target.

For `var=schematic`, the cast reports:

| Variable | Value |
| --- | --- |
| `<skill.var.schematic_success>` | `true` when the preview is accepted, otherwise `false`. |
| `<skill.var.schematic_error>` | Empty on success; error code on failure. |
| `<skill.var.schematic_count>` | Number of block states accepted for the preview. |
| `<skill.var.schematic_ticks>` | Resolved lifetime in ticks; zero means until removed. |
| `<skill.var.schematic_name>` | Name used to load the source. |
| `<skill.var.schematic_source>` | Resolved source: `mythic` or `worldedit`. |
| `<skill.var.schematic_rotation>` | Current normalized angle: `0`, `90`, `180`, or `270`. |
| `<skill.var.schematic_x>`, `_y`, `_z` | Retained rotation anchor after centering and offsets, in block coordinates. |
| `<skill.var.schematic_center>` | Whether Mythic centering was used. |
| `<skill.var.schematic_pasteair>` | Whether air was included for preview and paste. |

Check `_success` before using the result. Packet delivery follows the fake
visual service's per-viewer limits and lifecycle; an accepted preview is not
proof that the client has already received every block. Lifetime begins when
the cast is accepted. Short-lived previews can expire before all queued
blocks have been sent, especially when increasing the block-overlay limit.

## Packet delivery

Fake block updates are queued and grouped by 16 by 16 by 16 chunk sections.
A full section carries 4096 block states in one multi-block-change packet.
The service queues the section packets together and flushes the connection
once after the batch. The same per-viewer budgets cover schematic previews,
single fake blocks, refreshes and normal restoration:

```yaml
FakeVisuals:
  MaxBlocksPerPlayer: 32768
  MaxBlockChangesPerTick: 32768
  MaxBlockPacketsPerTick: 8
  MaxBlockStateBytesPerTick: 262144
```

`MaxBlockChangesPerTick` limits block-state changes.
`MaxBlockStateBytesPerTick` limits the estimated uncompressed server-protocol
payload of section block-state packets before protocol translation. It defaults
to 256 KiB per viewer per tick, with a minimum of 32 bytes. The estimate excludes
network framing, compression and restored block entity NBT; final client
network traffic depends on those factors and any protocol translation.
`MaxBlockPacketsPerTick` limits section packets and restored block entity
packets such as sign text together. Restoration NBT shares that packet-count
budget; it is outside the block-state byte estimate. Existing smaller settings
remain in effect until changed in `config.yml` and the server is restarted.
Block-entity restores submit their block-state batch before Bukkit sends NBT;
these sends can cause extra flushes. Model Engine keeps its own model transport.

With the defaults and no competing updates, a section-aligned 32 by 32 by 32
preview can send all 32768 block states in eight section packets, plus bundle framing, in one tick
when the payload fits the byte budget. Unaligned previews or sparse blocks
spread across more than eight sections take additional ticks. A low explicit
block-change or byte budget can also split a section across ticks.

MythicMobs uses this same chunk-section grouping for block changes. Model
Engine's packet bundles group child packets, with a default of 512 and a cap
of 4096; those counts describe packets rather than blocks or encoded bytes.
StarScript uses section packets and a shared block/entity transport. With
`BundlePackets=true`, both server and client 1.19.4+ use bundles of at most 512
child packets; older protocols use ordered writes and a shared flush.
Grouping reduces packet and flush overhead while
the byte budget bounds the block-state payload.

Repeated changes at a position collapse to the latest desired state. Normal
cleanup is queued too; plugin shutdown sends its final grouped restorations
before disabling the service.

Only chunks already sent to the viewer receive updates. Unexpired overlays
replay when those chunks arrive. Refreshes are queued every 20 ticks, so real
block updates can appear briefly while refresh packets wait for delivery.
The client predicts collision using its displayed blocks; server physics and
interactions use the real world.

## Failure results

| Error | Meaning |
| --- | --- |
| `INVALID_CONFIG` | Invalid ID/group, duration, limit, angle, result prefix, block data, or both center and respectorigin supplied. |
| `INVALID_TARGET` | Missing location/viewer, offline viewer, or mismatched world. |
| `INVALID_SCHEMATIC_NAME` | Missing, excessive, absolute, or escaping schematic name. |
| `INVALID_SCHEMATIC_SOURCE` | Source is not auto, mythic, or worldedit. |
| `MYTHIC_SCHEMATIC_NOT_FOUND` | Required Mythic schematic lookup failed. |
| `SCHEMATIC_NOT_FOUND` | No matching file in WorldEdit's configured directories. |
| `SCHEMATIC_TOO_LARGE` | File is empty or exceeds 16 MiB. |
| `UNSUPPORTED_SCHEMATIC_FORMAT` | Unsupported extension or provider cannot identify the format. |
| `SCHEMATIC_READ_FAILED` | Provider could not resolve, read, or convert the clipboard. |
| `SCHEMATIC_ORIGIN_OUT_OF_RANGE` | Saved origin offset exceeds the supported range. |
| `VOLUME_LIMIT` | Schematic bounding volume exceeds maxblocks. |
| `WORLDEDIT_UNAVAILABLE` | No enabled WorldEdit or FAWE provider. |
| `WORLDEDIT_INCOMPATIBLE` | Provider lacks the required clipboard API. |
| `PREVIEW_REJECTED` | Invalid destination, overlay capacity, or pending-restoration capacity. |

## See Also

- [rotateschematic](Skills-Mechanics-rotateschematic): turn a loaded preview with placeholder angles.
- [pasteschematicpreview](Skills-Mechanics-pasteschematicpreview): paste the current orientation into real blocks.
- [Per-player fake blocks and entities](Skills-FakeVisuals): ownership, delivery and lifecycle.
- [restorefakeblocks](Skills-Mechanics-restorefakeblocks): clear a preview early.
- [mapblocks](Skills-Mechanics-mapblocks): capture reusable block-state JSON from world regions or WorldEdit selections.
