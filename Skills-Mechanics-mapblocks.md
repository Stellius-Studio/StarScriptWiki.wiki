## Description

Captures block states between two corners, inside a named StarScript region,
or inside a WorldEdit/FAWE selection as reusable JSON in a skill variable.
Aliases: `captureblockmap`, `mapregion`.
Available in Free and Premium, with no PacketEvents requirement.

Capture reads the real blocks without changing the world or creating entities.
The result is reusable capture data; this mechanic does not display or recreate
it as packet blocks or entities.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `corner1` | `pos1` | First absolute `x,y,z` corner. | empty |
| `corner2` | `pos2` | Second absolute `x,y,z` corner. | empty |
| `region` | `zone` | Named StarScript region instead of corners. | empty |
| `selection` | `worldedit`, `we` | Capture a WorldEdit/FAWE player selection instead of corners or a StarScript region. | `false` |
| `player` | `selector` | Selection owner: `caster`, `self`, `trigger`, `target`, online UUID or exact name. Used with `selection=true`. | `caster` |
| `world` | | Loaded source world for corners. Regions and selections supply their own world. | target/origin world |
| `var` | `variable` | Destination skill variable name, nonblank and at most 128 characters. | `blockmap` |
| `includeair` | `air` | Record air, cave air and void air blocks too. | `false` |
| `maxblocks` | `limit` | Maximum scanned volume; allowed range 1 through 32768. | `4096` |

Corners, region, world, player and limit support MythicMobs placeholders. Choose
two corners, one StarScript region, or a WorldEdit selection. Combining them is
invalid.

## Capture two corners

```yaml
CaptureDisplay:
  Skills:
  - mapblocks{corner1="10,64,20";corner2="12,66,22";var=display} @origin
  - message{m="Captured <skill.var.display_count> blocks from <skill.var.display_volume> positions. Success=<skill.var.display_success>, error=<skill.var.display_error>"} @self
```

Both corner blocks are included, regardless of corner order. This example scans
a 3 by 3 by 3 area: 27 positions. Corners are absolute coordinates in one world;
relative `~` coordinates are not supported. Decimal values are floored,
including negative values (`-0.5` becomes block `-1`). Air is omitted unless
`includeair=true`.

Without `world`, a location or entity target supplies the source world. An
untargeted cast uses the skill origin's world. Use `world=world_name` to choose
a loaded world explicitly.

## Capture a named region

```yaml
CaptureStage:
  Skills:
  - createregion{id=stage;corner1="10,64,20";corner2="13,67,23"} @self
  - mapblocks{region=stage;var=stage_map;includeair=true}
```

`region` and `zone` select a persisted StarScript cuboid created with
[createregion](Skills-Mechanics-createregion). They do not read WorldGuard
regions; WorldEdit player selections use `selection=true` below. The region supplies its own world;
if `world` is also supplied, it must match that world.

Regions include their minimum boundary and exclude their maximum boundary.
The example scans block coordinates 10 through 12, 64 through 66, and 20 through
22. With fractional bounds, every block cell overlapping the region is
included: a range from `10.5` to `12.5` captures blocks 10, 11 and 12. A block
starting exactly on the maximum boundary is excluded. Empty dimensions fail.

## Capture a WorldEdit or FAWE selection

```yaml
CaptureSelection:
  Skills:
  - mapblocks{selection=true;player=caster;var=selection_map;maxblocks=4096}
```

This mode requires WorldEdit or FAWE, with the selected player's selection
already completed. It follows the actual selection shape, including noncuboid
selections. Only positions inside that shape produce block entries; omitted
air is still skipped.

`player` chooses the selection owner. Use `caster`, `self`, `trigger`, an online
player's UUID or exact name. With an entity target, `player=target` uses the
targeted player's selection. The selection supplies the world; an explicit
`world` must match it. The target location does not move the captured area.

The bounding box determines JSON origin, size, `_volume`, and the volume limit,
including positions outside a noncuboid shape. All chunks intersecting that
box must already be loaded. The mechanic reads the selection without changing
it. Corner and StarScript region modes remain usable without WorldEdit/FAWE.

## Read the result

For `var=display`, the skill receives:

| Variable | Value |
| --- | --- |
| `<skill.var.display>` | Compact JSON capture. |
| `<skill.var.display_count>` | Number of recorded blocks. |
| `<skill.var.display_volume>` | Number of scanned positions, including omitted air. |
| `<skill.var.display_success>` | `true` on success, `false` on failure. |
| `<skill.var.display_error>` | Empty on success; error code on failure. |

An all-air capture with air omitted succeeds with zero recorded blocks and an
empty palette. Its volume still counts all scanned positions. The limit applies
to this scanned volume, so excluding air does not allow a larger selection.

The destination JSON is cleared and both counts reset before capture. Check
the success variable before consuming or saving a map. An invalid destination
variable name returns `INVALID_CONFIG` without writing results.

All selected chunks must already be loaded. The entire vertical selection must
fit the world's build height. The mechanic never loads missing chunks. Capture
runs synchronously; keep areas small when casting it frequently.

| Error | Meaning |
| --- | --- |
| `INVALID_CONFIG` | Invalid/missing corners, incompatible selection options, an empty region dimension, invalid limit, or malformed capture data. |
| `REGION_NOT_FOUND` | No StarScript region has that ID. |
| `WORLD_NOT_FOUND` | The source world is unavailable. |
| `VOLUME_LIMIT` | Scanned volume exceeds the configured limit. |
| `WORLD_HEIGHT` | Selection extends outside the world's build height. |
| `CHUNK_NOT_LOADED` | At least one selected chunk is not loaded. |
| `PLAYER_NOT_FOUND` | The selection owner is not an online player. |
| `WORLDEDIT_UNAVAILABLE` | Selection mode needs enabled WorldEdit or FAWE. |
| `WORLDEDIT_INCOMPATIBLE` | The provider lacks the required selection/clipboard API. |
| `SELECTION_INCOMPLETE` | Complete the WorldEdit selection first. |
| `SELECTION_FAILED` | The provider could not read or evaluate the selection. |

## JSON format and persistence

```json
{
  "version": 1,
  "origin": {"world": "world", "x": 10, "y": 64, "z": 20},
  "size": {"x": 2, "y": 1, "z": 1},
  "palette": ["minecraft:stone", "minecraft:oak_stairs[facing=north,half=bottom,shape=straight,waterlogged=false]"],
  "blocks": [
    {"x": 0, "y": 0, "z": 0, "state": 0},
    {"x": 1, "y": 0, "z": 0, "state": 1}
  ]
}
```

The origin is the minimum bounding-box coordinate, and size covers the whole
scanned cuboid, including positions outside noncuboid selections. Each block
has nonnegative coordinates relative to the origin
and a zero-based `state` index into the palette. Full Bukkit BlockData strings
preserve facing, stair shapes, waterlogging and other block properties. Palette
values and entries follow first encounter in the X, Y, Z capture traversal.

The snapshot excludes block entity NBT, inventories, sign text, entities and
biomes. Later world changes do not update it. BlockData strings follow the
source Minecraft version; using them on another version may need conversion.

Skill variables are temporary. After checking success, use
[setstorage](Skills-Mechanics-setstorage) / [getstorage](Skills-Mechanics-getstorage)
or [writejson](Skills-Mechanics-writejson) / [readjson](Skills-Mechanics-readjson)
to keep a map for later casts or restarts. When writing a complete map with
`writejson`, omit `path` so the JSON is saved as a document.

## See Also

- [Per-player fake blocks and entities](Skills-FakeVisuals): existing viewer-only visual mechanics.
- [loadschematic](Skills-Mechanics-loadschematic): timed packet previews from saved WorldEdit/FAWE schematics.
- [createregion](Skills-Mechanics-createregion): create a named source region.
- [getblockstate](Skills-Mechanics-getblockstate): inspect one block state.
