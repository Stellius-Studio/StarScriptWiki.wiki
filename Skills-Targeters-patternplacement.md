# Pattern placement and limits

Available in **StarScript 1.1.5.0 and newer, Free and Premium**. These settings apply to
[`@geometry`](Skills-Targeters-geometry) and [`@imagemap`](Skills-Targeters-imagemap).
They return locations through MythicMobs' normal targeter API. MythicMobs' own particle
mechanic selects the audience and transport, including whatever batching the installed
provider supports and enables.

## Shared placement attributes

Both targeters accept these inputs:

| Input | Default | Meaning |
| --- | --- | --- |
| `center` / `base` | `origin` | Current skill origin; caster fallback only if that origin is unset |
| `center=caster` / `center=self` | | Caster location |
| `center=trigger` | | Trigger entity location |
| `center=target` | | First inherited entity, or first inherited location if the entity-target collection is empty |
| `center=targets` | | Bounded inherited entities; locations only if the entity-target collection is empty |
| `offsetx/offx/ox`, `offsety/offy/oy`, `offsetz/offz/oz` | `0` | World-space offsets |
| `rotationx/rotx/rx`, `rotationy/roty/ry`, `rotationz/rotz/rz` | `0` degrees | Local X, then Y, then Z rotations |
| `relative` | `false` | Apply caster pitch/yaw after local rotations |
| `scale` | `1` | Shared scale |
| `scalex/sx`, `scaley/sy`, `scalez/sz` | `1` | Additional per-axis scale; combined per-axis factors are capped to -64..64 |

`shape`, `center`, image `file` and numeric placeholders resolve on each cast where supported; `relative`, image `invert` and image `plane` are load-time options. Missing explicit centers produce no locations. Existing locations are cloned and never moved in place.

The order is per-axis scale, X/Y/Z rotations, optional caster orientation, world offset and center translation. Dimension limits apply before scale. Native MM location filters, conditions, sorting, skip and limit still run afterward. These helpers own their transformations and disable generic native location mutators; use the documented `ox/oy/oz` and `rx/ry/rz` keys rather than native `xo/yo/zo` or targeter `yaw/pitch`.

Inherited centers keep their existing collection order; the helper does not sort them
by distance or combine the entity and location collections.

The location cap applies before MM's particle `amount`, repeats and audience selection.
For example, 192 locations with `amount=10` can emit 1,920 particles per viewer per cast.

For example, this makes a vertical star centered on the caster:

```yaml
ExamplePlacedStar:
  Skills:
  - particles{particle=end_rod;amount=1;hS=0;vS=0;speed=0;y=0} @geometry{shape=star;petals=5;rad=3;points=160;center=caster;rx=90;oy=3}
```

Native filtering runs after these locations are constructed. Native `limit` can reduce
the final selection, but does not reduce the work needed to construct the initial mapping.
Use the targeter's `points` and global `MaxPoints` for that construction budget.

## Configuration and lifecycle

The following is a **merge fragment** for `plugins/StarScript/config.yml`. Keep your other
main settings. These keys are not a script's `Configuration:` binding or a targeter YAML file.

Existing installations receive the same fallback defaults without replacing their main config. Restart after changing main configuration limits. `/ss reload` refreshes script bindings and image files asynchronously.

```yaml
Targeters:
  Geometry:
    MaxPoints: 1024
    MaxOrigins: 16
    MaxRadius: 128
    MaxHeight: 256
  ImageMap:
    MaxPoints: 1024
    MaxOrigins: 16
    MaxWidth: 128
    MaxHeight: 256
    MaxFileBytes: 4194304
    MaxDimension: 512
    MaxPixels: 262144
    MaxImages: 32
    MaxTotalPixels: 2097152
```

The output cap is shared across all selected centers and across all rings/strands/rungs. Absolute ceilings are 8,192 points and 64 centers. Native `limit` is applied after mapping, so it does not replace the mapper's construction cap.

Images are local files only: no URLs, absolute paths, traversal, symbolic links or junction escapes. File bytes, header dimensions, decoded pixels, scan work and retained cache size are bounded. Image decoding uses a memory-backed stream, not ImageIO's temporary disk cache. Deleted files leave the active cache only on reload; existing bindings read the new cache after reload. Shutdown cancels loader work and releases retained images after `~onDisable` scripts have run.

Additional bounds:

| Setting | Default | Hard ceiling |
| --- | --- | --- |
| Geometry `MaxRadius` | 128 | 1,024 |
| Geometry `MaxHeight` | 256 | 2,048 |
| ImageMap `MaxWidth` | 128 | 1,024 |
| ImageMap `MaxHeight` | 256 | 2,048 |
| ImageMap `MaxFileBytes` | 4,194,304 | 8,388,608 |
| ImageMap `MaxDimension` | 512 | 2,048 |
| ImageMap `MaxPixels` | 262,144 | 1,048,576 |
| ImageMap `MaxImages` | 32 | 128 |
| ImageMap `MaxTotalPixels` | 2,097,152 | 8,388,608 |

Image width and height describe the whole canvas before shared scaling. An image whose
aspect-preserving dimensions exceed the configured bounds contributes no locations.

## See Also

- [Geometry targeter](Skills-Targeters-geometry)
- [Image map targeter](Skills-Targeters-imagemap)
- [Targeters](Skills-Targeters)
